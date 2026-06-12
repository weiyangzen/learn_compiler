# Research: sources/llvm-project/.github/workflows/libcxx-build-containers.yml

## Purpose
Builds Docker images used by libc++ CI.

## Important APIs/data structures
Single `build-and-push` job with package write permissions on pushes.

## Control flow
The job adjusts Docker storage, builds the image, logs in to GHCR, and pushes when appropriate.

## Dependencies
Depends on Docker, docker/login-action, GHCR credentials, and libc++ CI Docker context.

## Integration points
Keeps libc++ CI runtime images synchronized with workflow needs.

## Risks
Docker storage relocation and registry login are infra-sensitive; missing smoke tests can miss runtime tool gaps.

## Test/build signals
Docker build and optional push success are the signals.
