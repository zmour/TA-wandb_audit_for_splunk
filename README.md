Weights & Biases Audit Add-on for Splunk

**Download:** [weights-and-biases-audit-add-on-for-splunk_110.tgz](https://github.com/zmour/TA-wandb_audit_for_splunk/releases/latest)
Version 1.1.0 - Author: Ali Zemour (ali.zemour@gmail.com)

Collects the audit logs of a W&B Dedicated Cloud or Self-Managed instance (users, teams, projects, artifacts, API keys) through the vendor REST API (https://docs.wandb.ai/platform/hosting/monitoring-usage/audit-logging). Events are written as JSON (`sourcetype=wandb:audit`); each input keeps a checkpoint so nothing is collected twice, retries 429 and 5xx errors with backoff, and sends every call through the add-on proxy. The API key is stored encrypted in Splunk and never written to events or logs.

INSTALLATION
Install on a heavy forwarder or on the search head (Splunk Cloud: IDM or Victoria search head). Add an account with the vendor API key, set the proxy if needed, then create an input.

USAGE
- `sourcetype=wandb:audit`: audit logs.
- Default interval: 5 minutes for event logs, 1 hour for analytics.

CONFIGURATION
Configuration page (Splunk add-on standard): Account (secrets are stored encrypted in Splunk), Proxy (used by every outbound request), Logging (log level).

SUPPORT
Developer supported: ali.zemour@gmail.com

RELEASE NOTES
1.1.0
- Fixed: audit events written just before midnight UTC could be missed.
- New icons.

## License

Apache-2.0. Bundled libraries keep their own license.
