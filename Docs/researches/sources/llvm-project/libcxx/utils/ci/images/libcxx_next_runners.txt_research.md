# Research: sources/llvm-project/libcxx/utils/ci/images/libcxx_next_runners.txt

## Purpose
Pins the Docker image tag for the next libc++ runner image.

## Important APIs/Data Structures
Single ghcr.io/llvm/libcxx-linux-builder image reference.

## Control Flow
No control flow; consumers read the tag text.

## Dependencies
Depends on GHCR image availability.

## Integration Points
Used by CI image rollout workflows to refer to the next candidate runner image.

## Risks
A stale or missing image tag breaks consumers that pull it.

## Test/Build Signals
Signal is docker pull success for the listed image.
