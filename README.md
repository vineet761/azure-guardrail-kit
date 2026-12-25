# Azure guardrail kit

Small Terraform stacks that keep an Azure subscription safe and a service reliable.

**Status:** not yet deployed to a live Azure subscription.

## What is in it

| Folder | What it does |
| --- | --- |
| `policies/` | Four Azure Policy guardrails: allowed regions, required resource group tag, HTTPS-only storage, no public blob access |
| `slo-alerts/` | Fast and slow error budget burn-rate alerts for one service, based on Application Insights requests |
| `.github/workflows/checks.yml` | Format, validate and test on each pull request and push to main |
| `.github/workflows/drift.yml` | Daily check that Azure still matches the policy code; opens an issue if not |

## Design choices

- **Audit first.** Nothing blocks a deployment until you set it to `Deny`.
- **Tests without Azure.** `terraform test` uses a mocked provider.
- **Quiet logs.** The drift check throws the plan away and only reports that something changed.

## Run the tests

```bash
cd policies
terraform init -backend=false
terraform test
```

## Deploy

Follow [docs/setup.md](docs/setup.md).
