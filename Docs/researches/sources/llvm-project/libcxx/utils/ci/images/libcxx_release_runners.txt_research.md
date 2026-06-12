# Research: sources/llvm-project/libcxx/utils/ci/images/libcxx_release_runners.txt

## Purpose
Pins the Docker image tag for release libc++ runners.

## Important APIs/Data Structures
Single ghcr.io/llvm/libcxx-linux-builder image reference.

## Control Flow
No executable flow.

## Dependencies
Depends on GHCR image availability.

## Integration Points
Used by release/stable CI runner selection workflows.

## Risks
Stale tags can lose reproducibility or fail pulls if images are removed.

## Test/Build Signals
Signal is successful pull/use by CI.
