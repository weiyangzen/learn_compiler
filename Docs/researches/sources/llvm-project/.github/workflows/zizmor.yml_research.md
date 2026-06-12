# Research: sources/llvm-project/.github/workflows/zizmor.yml

## Purpose
This GitHub Actions workflow runs zizmor analysis on LLVM repository GitHub Actions configuration. It is scoped to changes under `.github/**` on pushes to `main` and pull requests, and it only runs when the repository owner is `llvm`.

## Important APIs/Data Structures
The workflow uses standard GitHub Actions YAML keys: `on`, top-level `permissions`, `jobs`, `runs-on`, job-level `permissions`, and `steps`. It pins `actions/checkout` to a full commit SHA with `persist-credentials: false`, and then invokes `zizmorcore/zizmor-action` pinned to a full commit SHA.

## Control Flow
The event filter starts the workflow only for `.github/**` changes. The single `zizmor` job is skipped unless `github.repository_owner == 'llvm'`. When active, it checks out the repository without retaining credentials, then runs the zizmor action, which also uploads SARIF because `security-events: write` is granted.

## Dependencies
The workflow depends on GitHub-hosted `ubuntu-24.04`, `actions/checkout`, and `zizmorcore/zizmor-action`. It also depends on GitHub code scanning/SARIF support through `security-events: write`.

## Integration Points
This integrates with repository security scanning for Actions workflows. The path filters make it part of the `.github` maintenance workflow rather than normal source validation. SARIF upload allows findings to appear in GitHub security/code scanning surfaces.

## Risks
The job is intentionally owner-gated, so forks and mirrors will not receive the same zizmor signal unless they alter the condition. Because the workflow grants SARIF upload permission, action pinning is important; this file uses SHA pins. The path filter excludes non-`.github` changes that might indirectly affect workflow behavior through referenced scripts outside this subset.

## Test/Build Signals
The main validation signal is successful execution of the `Run zizmor` job and successful SARIF upload. YAML syntax and permission regressions would surface as workflow startup failures. No compiler or BOLT build is involved.
