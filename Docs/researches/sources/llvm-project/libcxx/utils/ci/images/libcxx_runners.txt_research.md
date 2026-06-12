# Research: sources/llvm-project/libcxx/utils/ci/images/libcxx_runners.txt

## Purpose
Pins the default Docker image tag for libc++ runner containers.

## Important APIs/Data Structures
Single ghcr.io/llvm/libcxx-linux-builder image reference.

## Control Flow
No executable flow; run-buildbot-container reads it.

## Dependencies
Depends on GHCR image availability and Docker.

## Integration Points
Integrated with run-buildbot-container and CI runner provisioning.

## Risks
Incorrect tag directly affects local container reproduction and possibly CI parity.

## Test/Build Signals
Signal is docker pull/run success.
