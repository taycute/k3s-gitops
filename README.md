# k3s-gitops

Desired state for the single-node k3s cluster on .16, managed by Argo CD.

Argo CD watches this repo and syncs `apps/py-app` into the `apps-prod` namespace.
