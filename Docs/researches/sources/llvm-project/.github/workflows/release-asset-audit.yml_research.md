# Research: sources/llvm-project/.github/workflows/release-asset-audit.yml

## Purpose
Runs release asset uploader audit and files an issue when it fails.

## Important APIs/data structures
Jobs are `audit` and `notify-audit-failed`; audit uploads a `comment` artifact on failure.

## Control flow
The audit job checks out sources, runs `release-asset-audit.py`, and uploads the comment file if present. The notify job downloads that artifact, creates an app token, and files an issue via github-script.

## Dependencies
Depends on PyGithub, artifact upload/download, app-token secrets, and `release-asset-audit.py`.

## Integration points
Automates release asset provenance review for release events, schedules, dispatches, and PR tests.

## Risks
Notification only runs when audit fails and artifact exists; allowlist drift can create noisy issues.

## Test/build signals
Audit exit code, `comment` artifact, and filed issue are the signals.
