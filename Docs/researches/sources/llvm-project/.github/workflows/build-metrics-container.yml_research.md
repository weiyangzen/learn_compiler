# Research: sources/llvm-project/.github/workflows/build-metrics-container.yml

## Purpose
Builds and publishes the metrics container used by `.ci/metrics` automation.

## Important APIs/data structures
Jobs are `build-metrics-container` and `push-metrics-container`; the build action receives `container-name: metrics`, context `.ci/metrics`, and the metrics Dockerfile.

## Control flow
Changes to metrics files or the workflow trigger a container build, and main-branch pushes invoke the push action to publish to GHCR.

## Dependencies
Uses checkout, local build/push container actions, `.ci/metrics/Dockerfile`, and `GITHUB_TOKEN` for package publication.

## Integration points
Connects CI metrics scripts with a reproducible runtime image maintained by GitHub Actions.

## Risks
No explicit smoke command is configured, so successful Docker build may not prove metrics scripts run correctly.

## Test/build signals
Docker build and registry push success are the available workflow signals.
