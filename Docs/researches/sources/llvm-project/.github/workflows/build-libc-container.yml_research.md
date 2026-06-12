# Research: sources/llvm-project/.github/workflows/build-libc-container.yml

## Purpose
Builds and publishes the LLVM libc CI container for x86 and ARM runners.

## Important APIs/data structures
Jobs are `build-libc-container` and `push-libc-container`; matrix selects Ubuntu 24.04 x86 and ARM runners.

## Control flow
On libc container path changes, sparse checkout retrieves the libc Docker context and build action, builds `libc-ubuntu-24.04`, and publishes on main pushes.

## Dependencies
Uses local `.github/actions/build-container` and `.github/actions/push-container` plus GHCR package write permission on push.

## Integration points
Supports LLVM-libc workflows that need a consistent Ubuntu container environment.

## Risks
The matrix references `matrix.test-command` without defining it, so this workflow relies on the build action tolerating an empty test command.

## Test/build signals
Docker build and push action completion are the primary signals.
