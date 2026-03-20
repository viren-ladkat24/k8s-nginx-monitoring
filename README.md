Production-like Kubernetes setup with Nginx deployment, ConfigMap-based content injection, and Prometheus-Grafana monitoring.

## Architecture
User → Service → Pod → Container → ConfigMap → HTML
                    ↓
                Prometheus → Grafana
## Issue Faced
- Encountered 403 Forbidden after mounting PVC
- Root cause: volume mount overwrote default nginx content
- Solution: switched to ConfigMap for static content
