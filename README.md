# Zero-Trust MLOps Kubernetes Manifests (GitOps Governance)

[![Kyverno](https://img.shields.io/badge/Kyverno-v1.19.2%20Enforce-6D28D9?style=for-the-badge&logo=kubernetes&logoColor=white)](https://kyverno.io/)
[![eBPF](https://img.shields.io/badge/eBPF-NetworkPolicy-1D4ED8?style=for-the-badge&logo=linux&logoColor=white)](https://docs.aws.amazon.com/eks/latest/userguide/cni-network-policy.html)
[![Exploit Suite](https://img.shields.io/badge/Exploit%20Suite-3%2F3%20Passed-15803D?style=for-the-badge)](#empirical-exploit-verification-suite)

Declarative Kubernetes manifests for supply-chain admission governance, kernel-level eBPF micro-segmentation, IRSA-authenticated ingestion workloads, and automated penetration testing on Amazon EKS.

Part of the 3-repository GitOps architecture under the [**`zerotrust-mlops`**](https://github.com/zerotrust-mlops) organization alongside [`devsecops-data-factory`](https://github.com/zerotrust-mlops/devsecops-data-factory) (Application & CI) and [`mlops_infrastructure`](https://github.com/zerotrust-mlops/mlops_infrastructure) (Terraform IaC).

---

## 4-Layer Zero-Trust Security Architecture

![Defense-in-Depth 4-Layer Zero-Trust Security Architecture](docs/architecture/zero-trust-security-layers.png)

---

## Directory Layout

```text
mlops_k8s_manifests/
├── 01-security-policies/
│   ├── kyverno/
│   │   ├── install.sh                       # Helm installer for Kyverno into 'kyverno' namespace
│   │   ├── restrict-ecr-registry.yaml       # ClusterPolicy (Enforce): Private ECR + approved KFP registries only
│   │   └── disallow-latest-tag.yaml         # ClusterPolicy (Enforce): Blocks ':latest' and untagged images
│   └── network-policies/
│       ├── default-deny-all.yaml            # Drops all unsolicited Ingress & Egress in 'kubeflow'
│       ├── allow-pipeline-egress.yaml       # Whitelists DNS 53 + HTTPS 443; drops IMDS 169.254.169.254 & VPC CIDRs
│       └── allow-kfp-platform.yaml          # Scoped intra-namespace allow for Kubeflow Pipelines components
├── 03-workloads/
│   └── financial-agent-job.yaml             # Batch Job running ECR SHA image bound to IRSA 'financial-data-sa'
├── 04-exploit-tests/
│   ├── test1-blocked-public-image.yaml      # Attack 1: Docker Hub image attempt (Expected: Kyverno DENY)
│   ├── test2-blocked-latest-tag.yaml        # Attack 2: Mutable ':latest' tag attempt (Expected: Kyverno DENY)
│   ├── test3-metadata-ssrf-probe.yaml       # Attack 3: AWS IMDS 169.254.169.254 probe (Expected: eBPF DROP)
│   └── run_exploit_suite.sh                 # Automated verification harness (3 Passed, 0 Failed)
└── docs/architecture/                       # 4-layer Zero-Trust security architecture diagram
```

---

## Policy Enforcement & Deployment

```bash
# 1. Install Kyverno Admission Controller & Apply ClusterPolicies
cd 01-security-policies/kyverno
./install.sh
kubectl apply -f restrict-ecr-registry.yaml
kubectl apply -f disallow-latest-tag.yaml

# 2. Apply Kernel-Level eBPF NetworkPolicies in 'kubeflow'
cd ../network-policies
kubectl apply -f default-deny-all.yaml
kubectl apply -f allow-pipeline-egress.yaml
kubectl apply -f allow-kfp-platform.yaml

# 3. Execute IRSA-Authenticated Financial Ingestion Job
kubectl apply -f ../../03-workloads/financial-agent-job.yaml
kubectl wait --for=condition=complete job/financial-data-agent-job -n kubeflow --timeout=120s
kubectl logs -n kubeflow job/financial-data-agent-job
```

---

## Empirical Exploit Verification Suite

Run the automated suite to prove all three Zero-Trust controls live against the cluster:

```bash
bash 04-exploit-tests/run_exploit_suite.sh
```

| Test | Target Exploit | Guardrail | Verified Result |
| :--- | :--- | :--- | :---: |
| **Test 1** | Public Docker Hub image (`docker.io/library/python:3.11-slim`) | Kyverno `restrict-ecr-registry` | **PASS (Blocked)** |
| **Test 2** | Mutable `:latest` tag on private ECR image | Kyverno `disallow-latest-tag` | **PASS (Blocked)** |
| **Test 3** | AWS EC2 IMDS SSRF probe (`http://169.254.169.254/latest/meta-data/`) | eBPF `allow-pipeline-egress` | **PASS (Dropped)** |
