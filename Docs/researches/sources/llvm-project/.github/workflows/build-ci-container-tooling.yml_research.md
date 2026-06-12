# Research: sources/llvm-project/.github/workflows/build-ci-container-tooling.yml

## Purpose
Builds and optionally publishes CI tooling containers for formatting, linting, and ABI test tooling.

## Important APIs/data structures
Matrix entries define `container-name`, `test-command`, and optional Docker `target`; jobs are `build-ci-container-tooling` and `push-ci-container`.

## Control flow
On relevant container or requirements changes, the build job sparse-checks out Docker context and helper actions, builds each container through `.github/actions/build-container`, runs a smoke command, and push publishes on `main` pushes.

## Dependencies
Depends on local build/push container actions, the `github-action-ci-tooling` Dockerfile, LLVM formatting/linting requirements, and GHCR package permissions for pushes.

## Integration points
Feeds the containers used by PR formatting, linting, and ABI workflows, keeping tool availability versioned with workflow definitions.

## Risks
Smoke tests only check tool presence, not full workflow behavior; matrix target names must stay in sync with the Dockerfile stages.

## Test/build signals
Container build completion and matrix smoke commands like `clang-format --version`, `clang-tidy --version`, and `abi-compliance-checker --help` are the signals.
