# Research: sources/llvm-project/.github/renovate.json

## Purpose
Configures Renovate for dependency updates limited to GitHub configuration and workflow files.

## Important APIs/data structures
JSON object uses Renovate fields including `$schema`, `extends`, `includePaths`, `schedule`, `minimumReleaseAge`, `assignees`, `ignorePaths`, `groupName`, and `packageRules`.

## Control flow
Renovate scans `.github/**` on the weekly schedule, groups GitHub Actions dependency updates, applies a three-day release age, and skips configured package/file combinations.

## Dependencies
Depends on Renovate's GitHub Actions manager and schema; ignores container definitions under `.github/workflows/containers/**`.

## Integration points
Keeps workflow action pins and related GitHub automation dependencies current while avoiding runner image names and release-binaries Python pin churn.

## Risks
A narrow include path means non-GitHub dependency files are invisible; disabled package rules can leave important runtime pins stale.

## Test/build signals
Renovate validation and generated PRs are the primary signals; JSON parsing and schema conformance can be checked by Renovate itself.
