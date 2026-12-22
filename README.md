# Trend Micro Vision One Container Security Helm Chart

## Getting started

### Upgrading from cloudone-container-security-helm

If you are upgrading from the [Trend Micro Cloud One Container Security Helm chart]([cloudone-container-security-helm](https://github.com/trendmicro/cloudone-container-security-helm)), please follow these [instructions](docs/upgrade-from-cloud-one-helm.md).

### Installing Helm

Trend Micro Vision One Container Security components use the `helm` package manager for Kubernetes.

Helm 3 or later is supported when installing Trend Micro Vision One - Container Security components.
To get started, see the [Helm installation guide](https://helm.sh/docs/intro/install/).

### Kubernetes Network Policies with Container Security Continuous Compliance

Container Security Continuous Compliance enforces policies by leveraging [Kubernetes network policies](https://kubernetes.io/docs/concepts/services-networking/network-policies/) to perform isolation mitigation. Network policies are implemented by the [network plugin](https://kubernetes.io/docs/concepts/extend-kubernetes/compute-storage-net/network-plugins/).

To install Container Security, a network plugin with NetworkPolicy support is required to allow for network isolation mitigation.

- In Amazon Elastic Kubernetes Service (Amazon EKS), the [Calico network plugin](https://docs.aws.amazon.com/eks/latest/userguide/calico.html) can be used as network policy engine.
- In OpenShift 4.x, [OpenShift SDN](https://docs.openshift.com/container-platform/4.7/networking/network_policy/about-network-policy.html) supports using network policy in its default network isolation mode.
- In Azure Kubernetes Service (AKS), network policy are supported by [Azure Network Policies or Calico](https://docs.microsoft.com/en-us/azure/aks/use-network-policies).
- In Google Kubernetes Engine (GKE), you could enable [network policy enforcement](https://cloud.google.com/kubernetes-engine/docs/how-to/network-policy) for a cluster.

**Note**: If you are running Container Security in a **Red Hat OpenShift** environment, network isolation mitigation is only supported for pods whose security context is acceptable by oversight controller's SecurityContextConstraint.  If you want to let Container Security isolate pods that are not allowed by default, you can use overrides.yaml to override the default setting.

By default, Container Security Continuous Compliance will create a Kubernetes network policy on your behalf. If you want to create it manually, follow the steps below:
1. Change the value of `visionOne.policyOperator.enableNetworkPolicyCreation` to `false`, as seen below:

```
  visionOne:
    policyOperator:
      enableNetworkPolicyCreation: false
```

2. Create a network policy with `matchLabels` set to `trendmicro-vision-one-container-security/isolate: true` in your desired namespaces.

```
  apiVersion: networking.k8s.io/v1
  kind: NetworkPolicy
  metadata:
    labels:
      app.kubernetes.io/instance: trendmicro
    name: trendmicro-vision-one-container-security-isolate
  spec:
    podSelector:
      matchLabels:
        trendmicro-vision-one-container-security/isolate: "true"
    policyTypes:
    - Ingress
    - Egress
```

**Warning**: The network policy with matchLabels `trendmicro-vision-one-container-security/isolate: true` must exist in each application namespaces in order to perform proper isolation mitigation.

#### Automatic Revert of Isolation

Isolation applied by continuous compliance is automatically reverted when the policy violation no longer applies. This change in evaluation result could be caused by the policy changing or being disabled. Isolation applied through other mechanisms such as XDR response actions is not automatically reverted.

### Registering Cluster with Trend Micro Container Security

To use the Trend Micro Vision One Container Security components with your Kubernetes cluster, you must first register your cluster. There are two methods to register a cluster with Trend Micro Container Security:

**Warning**: Container Security components — including Scout, the runtime security agent — are not scheduled onto tainted nodes (for example, GPU node pools, spot/preemptible instances, or control-plane nodes) by default. To run them on tainted nodes, configure matching tolerations in your `overrides.yaml` file. See [Configure node selectors and tolerations for the Container Security components](#configure-node-selectors-and-tolerations-for-the-container-security-components).

1. [**Manual Registration**](#getting-a-container-security-bootstrap-token): Create a cluster in the Trend Micro Container Security console and obtain a bootstrap token or use the Public API to create a cluster and obtain a bootstrap token.
2. [**Automated Registration**](#using-automated-cluster-registration): Use the Vision One API key to automatically register all clusters with Trend Micro Container Security.

### Getting a Container Security bootstrap token

Manually registered clusters use a bootstrap token to initiate communication with _Trend Micro Vision One Container Security_.

To obtain a bootstrap token:
1. Navigate to the _Trend Micro Vision One Container Security_ console using https://portal.xdr.trendmicro.com/index.html#/app/server-cloud/container-inventory.

2. Click on _+ Add Cluster_ under the Kubernetes section.

3. Give your Kubernetes cluster a unique name.

4. Copy your bootstrap token, as it will be used during the installation process.

5. It is recommended to create an authentication secret as outlined in the [Use Existing Secrets for bootstrap token](#use-existing-secrets-for-bootstrap-token) section.

### Use Existing Secrets for bootstrap token and Proxy Credentials

#### Use Existing Secrets for bootstrap token

By default, the helm chart expects the bootstrap token to be provided through the `visionOne.bootstrapToken` helm value in the `overrides.yaml` file. This method creates an authentication secret in the same namespace where the Container Security components are installed but can expose the bootstrap token in helm values.

It is recommended to use the `useExistingSecrets.containerSecurityAuth: true` option and create a secret in the same namespace where the Container Security components will be installed. The secret should be named `trendmicro-container-security-bootstrap-token` with the key `bootstrap.token` set to the bootstrap token value. The bootstrap token expires after 24 hours, so you must have Container Security installed within that time frame.

```sh
kubectl create secret generic trendmicro-container-security-bootstrap-token --from-literal
bootstrap.token=<container-security-bootstrap-token> --namespace <trendmicro-namespace>
```

Then, set the `useExistingSecrets.containerSecurityAuth: true` in the `overrides.yaml` file.
```yaml
useExistingSecrets:
  containerSecurityAuth: true
```

#### Use Existing Secrets for Proxy Credentials

For more details on configuring a proxy, see the [Configure Container Security to use a proxy](#configure-container-security-to-use-a-proxy) section.

If you are outbound proxy for the Container Security components, you can also set the `useExistingSecrets.outboundProxy: true` in the `overrides.yaml` file and create a secret in the same namespace as chart installation. The secret should be named `trendmicro-container-security-outbound-proxy-credentials`. For secret format, see the [Proxy Credentials Secret Template](./templates/outbound-proxy.yaml).

### Using automated cluster registration

Trend Vision One Container Security users can configure automated cluster registration
to automate the management of cluster lifecycle. This feature enables clusters to be automatically registered clusters with Trend Vision One Container Security when the Container Security is installed and unregistered when the Container Security is uninstalled. This also allows users to register multiple clusters with a single Vision One API key instead of manually registering each cluster.

To use automated cluster registration:
1. Navigate to the _Trend Micro Vision One_ console using https://portal.xdr.trendmicro.com/

2. Create a Vision One API Key with a role that contains only the "Automatically register cluster" permission

3. Put the Vision One API Key into a secret called `trendmicro-container-security-registration-key` with the key `registration.key` in the same namespace where the Container Security components are installed.

4. Install the Container Security Helm chart using the values `visionOne.clusterRegistrationKey: true` and `visionOne.groupId=<your cluster group ID>`. You can optionally define the cluster name by setting either `visionOne.clusterName` or `visionOne.clusterNamePrefix`, if these are not specified the name will be a random string. An existing policy can also be assigned to the cluster by setting `visionOne.policyId=<your policy ID>`. You can also map the cluster to its cloud resource by setting `visionOne.resourceId=<your cluster's ARN or resource path>`.

### Override configuration defaults

Helm uses a file called `values.yaml` to set configuration defaults. You can find detailed documentation for each of the configuration options in this file.

You can override the defaults in this file by creating an `overrides.yaml` file and providing the location of this file as input during installation. The `visionOne.bootstrapToken` should be overridden in the `overrides.yaml` file.

**Note**: If you create a file to override the values, make sure to copy the structure from the chart's `values.yaml` file. You only need to provide the values that you are overriding.

### Installing the Container Security Helm chart

1. Create a file called overrides.yaml that will contain your cluster-specific settings. You can find these values in the Container Security console or Container Security API when creating a cluster. The [Values.yaml](values.yaml) file can be used as a reference when creating your overrides file.

**Note**: If your cluster has any tainted nodes (GPU pools, spot/preemptible instances, control-plane nodes), review the node taints and add the required tolerations in your `overrides.yaml` file before installing, otherwise no Container Security component will run on those nodes. See [Configure node selectors and tolerations for the Container Security components](#configure-node-selectors-and-tolerations-for-the-container-security-components).

2. Use `helm` to install Container Security components with your cluster-specific settings. We recommend that you run Container Security in its own namespace.

#### Install from Public ECR (recommended)

The chart is published to Public ECR as an OCI artifact. This method does not require a `helm repo add` step.

To install into an existing Kubernetes namespace:

```sh
  helm install \
    --values overrides.yaml \
    --namespace ${namespace} \
    trendmicro \
    oci://public.ecr.aws/trendmicro/container-security/trendmicro-container-security
```

In the example below, we create a new namespace by using `helm`'s `--create-namespace` option:

```sh
  helm install \
    --values overrides.yaml \
    --namespace trendmicro-system \
    --create-namespace \
    trendmicro \
    oci://public.ecr.aws/trendmicro/container-security/trendmicro-container-security
```

If the `--version` option is not specified, Helm installs the latest version of the chart. You can also make this explicit by passing `--version "*"`, which selects the latest available version:

```sh
  helm install \
    --values overrides.yaml \
    --namespace ${namespace} \
    --create-namespace \
    --version "*" \
    trendmicro \
    oci://public.ecr.aws/trendmicro/container-security/trendmicro-container-security
```

To install a specific version, see [Install a specific version of the Container Security helm chart](#install-a-specific-version-of-the-container-security-helm-chart).

#### Install from the Helm chart repository

The chart is also published as a classic Helm chart repository (with an `index.yaml`). Use this method if you prefer `helm repo add`, or if your tooling expects a Helm repository URL (for example, Terraform `helm_release`, Argo CD, or Flux `HelmRepository`).

Add the repository and list the available chart versions:

```sh
  helm repo add trendmicro https://trendmicro.github.io/visionone-container-security-helm
  helm repo update trendmicro
  helm search repo trendmicro/trendmicro-container-security --versions
```

Install the chart:

```sh
  helm install \
    --values overrides.yaml \
    --namespace trendmicro-system \
    --create-namespace \
    trendmicro \
    trendmicro/trendmicro-container-security
```

#### Alternative: Install from GitHub

If you cannot reach Public ECR or GitHub Pages, you can install from the GitHub source archive:

```sh
  helm install \
    --values overrides.yaml \
    --namespace trendmicro-system \
    --create-namespace \
    trendmicro \
    https://github.com/trendmicro/visionone-container-security-helm/archive/main.tar.gz
```

For more information about `helm install`, see the [Helm installation documentation](https://helm.sh/docs/helm/helm_install/).

**Note**: If you are running Container Security in a pure **AWS EKS Fargate** environment, you may need to adjust your Fargate profile to allow pods in a non-default namespace (ex: `trendmicro-system`) to be scheduled. See [AWS documentation](https://docs.aws.amazon.com/eks/latest/userguide/fargate-profile.html) for more information on Fargate profiles.

**Note**: If you are running Container Security in a **Red Hat OpenShift** environment, the Helm Chart creates a [Security Context Constraint](https://docs.openshift.com/container-platform/4.7/authentication/managing-security-context-constraints.html) to allow Container Security components to have the minimum security context requirements to run.

**Note**: If you are running Container Security in a cluster where Pod Security Admission is available and you have runtime security enabled, ensure the namespace where Container Security is installed is using the [privileged Pod Security Standards policy](https://kubernetes.io/docs/concepts/security/pod-security-standards/#privileged).

### Upgrade a Trend Micro Vision One Container Security deployment

To upgrade an existing installation to the latest version:

#### Upgrade from Public ECR (recommended)

```sh
  helm upgrade \
    --values overrides.yaml \
    --namespace ${namespace} \
    trendmicro \
    oci://public.ecr.aws/trendmicro/container-security/trendmicro-container-security
```

**Note**: Helm will override or reset values in `overrides.yaml`. If you want to use the values you had previously, use the [--reuse-values](https://helm.sh/docs/helm/helm_upgrade/) option during a Helm upgrade:

```sh
  helm upgrade \
    --namespace ${namespace} \
    --reuse-values \
    trendmicro \
    oci://public.ecr.aws/trendmicro/container-security/trendmicro-container-security
```

#### Upgrade from the Helm chart repository

If you have added the Helm chart repository (see [Install from the Helm chart repository](#install-from-the-helm-chart-repository)), refresh the repository index first so Helm picks up the latest chart version:

```sh
  helm repo update trendmicro
  helm upgrade \
    --values overrides.yaml \
    --namespace ${namespace} \
    trendmicro \
    trendmicro/trendmicro-container-security
```

To keep your previously used values, use `--reuse-values`:

```sh
  helm repo update trendmicro
  helm upgrade \
    --namespace ${namespace} \
    --reuse-values \
    trendmicro \
    trendmicro/trendmicro-container-security
```

#### Alternative: Upgrade from GitHub

```sh
  helm upgrade \
    --values overrides.yaml \
    --namespace ${namespace} \
    trendmicro \
    https://github.com/trendmicro/visionone-container-security-helm/archive/main.tar.gz
```

### Uninstall the Container Security Helm chart

You can delete all of the resources created by a helm chart using Helm's `uninstall` command:

**Warning**: `helm uninstall` and `kubectl delete namespace` are destructive commands, and will delete all of the associated resources.

```sh
  helm uninstall trendmicro --namespace ${namespace}
```

Use the `helm list --all-namespaces` command to list installed releases in all namespaces.

If you created a `trendmicro-system` namespace during install, and don't have any other components in the `trendmicro-system` namespace, you can delete the namespace by running `kubectl delete namespace trendmicro-system`.

By default, Container Security Continuous Compliance will create a Kubernetes network policy for you. The created network policies will be cleaned up, even if the chart is uninstalled. To clean them up, run:

```sh
  kubectl delete networkpolicy -l app.kubernetes.io/instance=trendmicro --all-namespaces
```

**Warning**: If you have running Pods that are isolated by a network policy, removing the network policy will give them network access again.

## Documentation

- [Trend Micro Vision One Container Security Documentation](https://docs.trendmicro.com/en-us/documentation/article/trend-vision-one-container-security)

## Advanced topics

### Install a specific version of the Container Security helm chart

To install a specific version, append the `--version` flag when using Public ECR. For example, to install version 3.6.0:

```sh
  helm install \
    --values overrides.yaml \
    --namespace ${namespace} \
    --create-namespace \
    --version 3.6.0 \
    trendmicro \
    oci://public.ecr.aws/trendmicro/container-security/trendmicro-container-security
```

If you have added the Helm chart repository (see [Install from the Helm chart repository](#install-from-the-helm-chart-repository)), refresh the index and pass `--version` the same way:

```sh
  helm repo update trendmicro
  helm install \
    --values overrides.yaml \
    --namespace ${namespace} \
    --create-namespace \
    --version 3.6.0 \
    trendmicro \
    trendmicro/trendmicro-container-security
```

Alternatively, using the GitHub archive for a tagged release:

```sh
  helm install \
    --values overrides.yaml \
    --namespace ${namespace} \
    --create-namespace \
    trendmicro \
    https://github.com/trendmicro/visionone-container-security-helm/archive/3.6.0.tar.gz
```

### Enabling or disabling a specific component

If desired, specifics components of the Container Security helm chart can be enabled or disabled individually using an overrides file.
For example, you can choose to enable the runtime security component by including the below in your `overrides.yaml` file:
```yaml
  visionOne:
    runtimeSecurity:
      enabled: true
```

### Scaling the admission controller

`admission-controller` is stateless (no client-go caches, no leader election), and every
replica sits behind the same Kubernetes Service, so traffic load-balances across replicas
automatically. On clusters with high admission request volume, you can increase
throughput by adding replicas instead of increasing `resources.admissionController`:
```yaml
replicas:
  admissionController: 3
```
This raises admission capacity without a larger per-pod footprint, and adds redundancy
if a pod is unavailable during an upgrade or eviction.

### Managing Container Security policies with Policy as Code

To learn more about managing Container Security policies with custom resources and policy operator, see the [Policy as Code documentation](./docs/policy-as-code.md).

### Configure Container Security to use a proxy

You can configure Container Security to use either a socks5 proxy or http proxy by setting the `httpsProxy` value.
For example, you can configure a socks5 proxy with authentication in your `overrides.yaml` file this way:
```
proxy:
  httpsProxy: socks5://10.10.10.10:1080
  username: user
  password: password
```

For http proxy, you can configure it this way:
```
proxy:
  httpsProxy: http://10.10.10.10:3128
  username: user
  password: password
```

### Runtime vulnerability scanning for OpenShift

On OpenShift, new namespaces created after installing container security need to be configured by upgrading container security to create RBAC resources and provide scanners in the new namespaces the required privileges.

When uninstalling the Trend Micro Helm chart, the associated **ServiceAccounts** and **ClusterRoleBindings** used to assign security context constraints to scanner pods will also be removed. To uninstall, run:

```sh
helm uninstall trendmicro -n trendmicro-system
```

***Troubleshooting Installation Issues***: If you encounter an error preventing the uninstallation of the Helm chart, run the following cleanup script to ensure all remaining resources are removed, run the following script with admin privileges:

```sh
./scripts/openshift-cleanup.sh
```
After running the script, proceed with the Helm uninstall as usual.

### Enable FIPS mode for container security

If you are running Container Security in an environment that requires [FIPS 140](https://csrc.nist.gov/projects/cryptographic-module-validation-program) compliance (for example, U.S. federal workloads or Red Hat OpenShift clusters installed in FIPS mode), you can enable FIPS mode to have Container Security pull FIPS-compliant variants of its container images.

To enable FIPS mode, add the following to your `overrides.yaml` file:

```yaml
visionOne:
  fipsMode:
    enabled: true
```

**Note**: Only enable FIPS mode if your cluster nodes and the container runtime are themselves configured for FIPS compliance. Enabling FIPS mode on a non-FIPS cluster will result in runtime errors due to incompatibilties in fips crypto.

### Enable runtime security on AWS bottlerocket

You can run runtime security on AWS bottlerocket nodes by adding these configurations in your `overrides.yaml` file:
```yaml
securityContext:
  scout:
    scout:
      allowPrivilegeEscalation: true
      privileged: true
```

### Enable runtime security on SELinux-enforcing clusters

On nodes that run SELinux in enforcing mode, the container runtime socket (for example CRI-O's `crio.sock`, labeled `container_var_run_t`) is not reachable from the default `container_t` SELinux domain. The Scout container dials this socket for performing malware and secret scans, so it must run in the `spc_t` (super-privileged container) SELinux domain.

This is applied automatically on **Red Hat OpenShift** (detected via the `security.openshift.io/v1` API group). For non-OpenShift clusters that also run SELinux in enforcing mode (for example kubeadm, RKE2, or k3s on RHEL/Fedora/CentOS nodes), enable it explicitly by adding the following to your `overrides.yaml` file:

```yaml
securityContext:
  scout:
    scout:
      seLinuxCompatible: true
```

**Note**: The `spc_t` type must be available on the target nodes (provided by the `container-selinux` policy, which is installed by default on RHEL/Fedora). On OpenShift this is permitted by the Scout SecurityContextConstraint, which allows `seLinuxContext: RunAsAny`.

### Configure Runtime Container Interface

You can configure Container Security to customize container runtime interface.
For example, you can specify a custom path:

```
scout:
  falco:
    cri:
      socket: "/run/cri/containerd.sock"
```

You can also configure a custom path for k0s or k3s. For example:

```
scout:
  falco:
    k0s:
      socket: "/run/k0s/containerd.sock"
```

### Add capabilities to runtime vulnerability scanner

Runtime vulnerability scanner needs the privilege to access all directories and files in an image. `DAC_READ_SEARCH` is needed when the file permissions do not allow scanner to access the files or directories in an image. In this case, you can add `DAC_READ_SEARCH` to the `scanner`'s capabilities

```
securityContext:
  scanner:
    target:
      capabilities:
        add: ["DAC_READ_SEARCH"]
```

### Configure node selectors and tolerations for the Container Security components

To configure the scheduling of the Container Security components, you can set the `nodeSelector` and `tolerations` values in your `overrides.yaml` file:
```yaml
nodeSelector:
  defaults: # Node selector applied to all components except those with specific node selectors below
    kubernetes.io/arch: arm64

  admissionController: # Node selector applied to specific component
    kubernetes.io/arch: amd64

tolerations:
  defaults: # Tolerations applied to all components except those with specific tolerations below
  - key: kubernetes.io/arch
    operator: Equal
    value: amd64
    effect: NoSchedule

  admissionController: # Tolerations applied to specific component
  - key: kubernetes.io/os
    operator: Exists
    effect: NoSchedule
```

**Note**: Each component also accepts its own `tolerations.<component>` key, such as `tolerations.scout`, `tolerations.admissionController`, or `tolerations.scanner`. If a component-specific key is not set, the component falls back to `tolerations.defaults`. Only `tolerations.defaults` is declared in `values.yaml`; the component-specific keys are not. Use the component-specific key to target only the component you want to place on the node — for example, `tolerations.scout` places only the runtime security agent (Scout) — or `tolerations.defaults` if you want all components to be able to schedule on that node.

Common tainted-node scenarios. The examples below use `tolerations.scout`, so only the runtime security agent (Scout) is placed on the tainted node; switch the key to `tolerations.defaults` if you want all components to be able to schedule there. Adjust the toleration values to match the taints actually present on your nodes (verify with `kubectl describe node <node>`).

Control-plane / master nodes. To allow Scout to run on the control-plane nodes, tolerate the control-plane taint:
```yaml
tolerations:
  scout:
  - key: node-role.kubernetes.io/control-plane
    operator: Exists
    effect: NoSchedule
```

GPU node pools. To allow Scout to run on nodes that are tainted as a GPU pool, tolerate the GPU taint:
```yaml
tolerations:
  scout:
  - key: nvidia.com/gpu
    operator: Exists
    effect: NoSchedule
```

Spot / preemptible instances. GKE and EKS do not taint spot/preemptible nodes by default — this toleration is only needed if a taint has been added to your spot nodes. The exact taint key for spot/preemptible capacity is cloud-provider-specific. Use the taint key your provider actually applies:
- Google Kubernetes Engine (GKE): `cloud.google.com/gke-spot`
- Amazon EKS: `eks.amazonaws.com/capacityType` with value `SPOT`

```yaml
tolerations:
  scout:
  # GKE example
  - key: cloud.google.com/gke-spot
    operator: Exists
    effect: NoSchedule
  # EKS example (uses a value match)
  - key: eks.amazonaws.com/capacityType
    operator: Equal
    value: SPOT
    effect: NoSchedule
```

For scanner pods you have two options for configuring node selectors and tolerations:
1) Set the `nodeSelector` and `tolerations` values in your `overrides.yaml` file similar to the other components as mentioned above. For example:
```yaml
nodeSelector:
  defaults: # Node selector applied to all components except scanner pods
    kubernetes.io/arch: arm64

  scanner: # Node selector applied to the scanner pods
    kubernetes.io/arch: amd64

tolerations:
  defaults: # Tolerations applied to all components except scanner pods 
  - key: kubernetes.io/arch
    operator: Equal
    value: amd64
    effect: NoSchedule

  scanner: # Tolerations applied to the scanner pods
  - key: kubernetes.io/os
    operator: Exists
    effect: NoSchedule
```
2) Inherit node selectors and tolerations - Since they run images from the pods being scanned, you can configure the scanner to inherit the node selectors and tolerations from the owner resource (ie. deployment, daemonset, pod, etc.):
```yaml
nodeSelector:
  inheritNodeSelectorScanner: true # Inherit node selector from the owner resource (default: false)

  filterNodeSelectorScanner: # Only inherit node selector specified in the filter (default: all node selectors are inherited)
    kubernetes.io/arch: amd64

tolerations:
  inheritTolerationsScanner: true # Inherit tolerations from the owner resource (default: false)

  filterTolerationsScanner: # Only inherit tolerations specified in the filter (default: all tolerations are inherited)
  - key: kubernetes.io/arch
    operator: Equal
    value: amd64
    effect: NoSchedule
```

### Configure pod priority for the Container Security components

By default, all V1CS component pods run at Pod Priority 0 — the same as ordinary application workloads. Under node resource pressure, the Kubernetes kubelet preferentially evicts the lowest-priority pods first, so V1CS components can be evicted exactly when they are needed most. The chart can optionally create a single chart-owned `PriorityClass` (`trendmicro-v1cs-security`, value `10,000,000`) shared by all V1CS components, and assign it via `priorityClassName.create` / `priorityClassName.default` (or per-component keys) in `overrides.yaml`.

Ephemeral scan-job pods (vulnerability, secret, malware) are not covered by `priorityClassName.default`. Set `priorityClassName.scanJob` to tag them with a PriorityClass. In cases where scan jobs cannot be created due to a lack of resources, it is highly recommended to set a dedicated resource quota for scan job pods. Prefer a class with `preemptionPolicy: Never` and a low value (e.g. 0) so scan pods can never preempt customer workloads.

See [Configure pod priority](docs/pod-priority.md) for the full configuration reference, trade-offs, and migration notes.

### Running scan jobs in namespaces governed by a LimitRange

When namespaces have different LimitRanges, no single `resources.scanner` value may be admissible in all of them. In this case, set both `resources.scanner.requests` and `resources.scanner.limits` to `null` in `overrides.yaml`:

```yaml
resources:
  scanner:
    requests: null
    limits: null
```

Scan-job pods then have no resource declarations, and Kubernetes applies each namespace's LimitRange at admission. This applies to the vulnerability, secret and malware scan jobs, which share one template. Compliance scan jobs use `resources.complianceScanner` and are not affected. Setting `visionOne.scanManager.activeDeadlineSeconds: 600` is recommended with this configuration.

Before using this configuration, check the following in each scanned namespace:

* **LimitRange `default` must be memory-only.** A CPU `default` (including the value Kubernetes back-fills from a CPU `max` when the LimitRange is created) injects a CPU limit onto scan containers. The chart intentionally omits CPU limits on scan containers to avoid throttling. A CPU value under `defaultRequest` is safe because it only sets requests.
* **Each scanned namespace needs a LimitRange with `type: Container`.** Kubernetes back-fills `default` and `defaultRequest` from `min` and `max`, so any Container-type LimitRange provides injection. Without any LimitRange, scan pods run as BestEffort and are the first to be evicted under memory pressure.
* **Two configurations reject scan pods.** A compute ResourceQuota in a namespace with no LimitRange, and a Pod-type LimitRange that sets only `max`, both cause scan pods to be rejected.
* **Use exactly `null`.** An empty string fails API validation, and an empty map (`{}`) is not equivalent to `null`.
* **Leave `resources.defaults` set to `{}`.** A null `resources.scanner` falls back to `resources.defaults`; if it declares resources, those are rendered onto the scan-job containers and the namespace LimitRange never supplies them. (In the stock chart `resources.defaults` is already set to `{}`.)

This configuration is supported from chart 3.5.x. Its behavior is verified, but it is not covered by a formal contract, so review it when upgrading if the scan-job template changes.


### Configuring logging for the Container Security components

You can configure the logging for all components by setting the `logConfig` value in your `overrides.yaml` file:

```yaml
logConfig:
  logLevel: info # Sets the log verbosity level. Supported values are debug, info, and error. Overrides the logLevel set for each component
  logFormat: json # Sets the log encoder. Supported values are json and console
  stackTraceLevel: error # Sets the level above which stacktraces are captured. Supported values are info, error or panic
  timeEncoding: rfc3339 # Sets the time encoding format. Supported values are epoch, millis, nano, iso8601, rfc3339 or rfc3339nano
```

You can also configure the log level for each component individually by setting the `logLevel` value for the component in your `overrides.yaml` file:

```yaml
visionOne:
  admissionController:
    logLevel: debug
```

### Configuring access to private registries for image signature verification deployment rules

To verify signatures for images stored in private registries, the admission controller requires access to the registry through imagePullSecrets to retrieve and verify the signature bundles.
We provide two options for specifying the source of the required imagePullSecrets:
1) **readPullSecretsFrom:** `trendMicroNamespace` (default) - Create the imagePullSecrets manually in the trendmicro namespace (trendmicro-system). The admission controller directly reads these secrets from its own namespace and does not need any extra privileges into other namespaces for signature verification using this option. Note that signature verification will fail if the necessary imagePullSecrets are not created.
Here is a kubectl command to create an example imagePullSecret named regcred in the trendmicro-system namespace:
```bash
kubectl create secret docker-registry regcred --docker-server=<your-registry-server> --docker-username=<your-name> --docker-password=<your-password> --namespace=trendmicro-system
```
2) **readPullSecretsFrom:** `customerNamespace` - Grants access to the admission controller to read the imagePullSecrets directly from the image deployment namespace. During deployment, the admission controller will look for the imagePullSecret reference in the pod specification (reference directly defined in the pod specification or automatically injected by a service account) and get the secret into the trendmicro namespace for signature verification. The admission controller only accesses secrets referenced by the image currently being deployed and discards them after rule evaluation.

To configure the options, you can set the `readPullSecretsFrom` value in your `overrides.yaml` to either `trendMicroNamespace` or `customerNamespace` as follows:
```yaml
admissionController:
  readPullSecretsFrom: trendMicroNamespace # or customerNamespace
```

### Configuring Falco event outputs

You can enable Falco event outputs to stdout or syslog by setting values under `scout.falco` in your `overrides.yaml` file:

```yaml
scout:
  falco:
    stdout_enabled: true # Enable stdout output for Falco events.
    syslog_enabled: true # Enable syslog output for Falco events
```

Note: Enabling stdout output will cause large amounts of logs to be generated. Enable these if the events are being consumed from the respective channel. Container security will only consume the events from the grpc channel.

### Falco event outputs sensitive data redaction

To hide sensitive fields for runtime security events, add `scout.falco.sanitizer_output` to the `overrides.yaml` file.
The `scout.falco.sanitizer_output.patterns` field uses the key-value pairs that have a Falco event field as the key and a regular expression as the value. Note the regular expression shall follow pcre2 syntax.
(See [the fields supported by Falco](https://falco.org/docs/reference/rules/supported-fields/) for more information.) The regular expression determines if the string matching the pattern should be hidden in the event output. The redaction occurs in both output and output_fields in a Falco event. For example:

```yaml
scout:
    falco:
        sanitizer_output:
            enabled: true
            patterns:
                proc.pcmdline: (?<=--password\s)\s?(\S+)
                fd.sip: (?<=169\.254\.)(\S+)
```

In your Falco event and V1CS UI you will see:

```
proc.pcmdline=sampleProgram --password ********
```

### Configuring OCI repository artifacts for Falco Custom Rules

To learn more about configuring OCI repository artifacts for falco custom rules, see the OCI repo docs [here](./docs/oci-artifact-with-falcoctl.md).
Note that this feature is subject to breaking changes in the future.

### Least Privileged mode

Falco runs in full privileged mode by default. For the sake of security, you can enable `least_privileged` to make Falco to run in the least privileged mode. In this case, Falco will be non-privileged container with minimum capabilities added.

```yaml
scout:
  falco:
    least_privileged: true
```

### Argo CD Uninstallation Guide

For Argo CD deployments, we provide a cleanup script to help with the uninstallation process. We recommend running this script during or after uninstallation to ensure complete removal of all components.

For detailed instructions on using the Argo CD cleanup script, please refer to the [Argo CD cleanup script documentation](./scripts/argocd-cleanup.md).

## Falco Version Matrix

The following matrix shows the Falco version that is bundled with each Helm chart version:

| **Helm Chart Version** | **Falco Version** |
|------------------------|-------------------|
| 3.1.x                  | 0.39.2            |
| 3.0.x                  | 0.39.2            |

## Troubleshooting

### Access logs
Most issues can be investigated using the application logs. The logs can be accessed using `kubectl`.

* Access the logs for the admission controller using the following command:
```sh
  kubectl logs deployment/trendmicro-admission-controller --namespace ${namespace}
```

* Access the logs for the runtime security component using the following command, where container can be one of `scout`, or `falco`:
```sh
  kubectl logs daemonset/trendmicro-scout --namespace ${namespace} -c ${container}
```

* Access the logs for Oversight controller (Continuous Compliance policy enforcement) using the following command:
```sh
  kubectl logs deployment/trendmicro-oversight-controller --namespace ${namespace}
```

### Collect support logs
To help debug issues reported in support cases, a log collection script is provided for customer use.

To enable debug logging, set the `logConfig.logLevel` to `debug` in the `overrides.yaml` file and upgrade the helm chart.
```yaml
logConfig:
  logLevel: debug
```

Gather logs using the following command:

```sh
./scripts/collect-logs.sh
```

The following environment variables are supported for log collection:

| Environment variable      | Description                             | Default                                                                                        |
| ------------------------- |:----------------------------------------|:-----------------------------------------------------------------------------------------------|
| RELEASE                   | Helm release name                       | `trendmicro`                                                                         |
| NAMESPACE                 | The namespace that the helm chart is deployed in | Current namespace declared in `kubeconfig`. If no namespace setting exists in `kubeconfig`, then `trendmicro-system` will be used. |

