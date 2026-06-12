# Research: sources/llvm-project/.github/workflows/build-ci-container.yml

## Purpose
Builds Linux CI container variants for x86_64 and ARM64, including the base and agent targets.

## Important APIs/data structures
Matrix fields include runner, container suffix, and a C++ smoke `test-command`; push job publishes built images on `main` pushes.

## Control flow
The workflow sparse-checks out the CI Docker context, builds matrix targets through `.github/actions/build-container`, verifies clang++ can build and run a hello-world program, then invokes `.github/actions/push-container` when triggered by push.

## Dependencies
Depends on Depot Ubuntu runners, local build/push container actions, GHCR package permissions, and the `github-action-ci` Dockerfile stages.

## Integration points
Supplies the `ci-ubuntu-24.04` images used by post-commit analyzer, premerge, and other Linux CI workflows.

## Risks
Matrix image naming logic must match consumers; smoke coverage is basic and may not catch missing specialized tools.

## Test/build signals
Container build success and the clang++ hello-world test are the main signals; push success confirms registry integration.
