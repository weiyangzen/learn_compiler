# Research: sources/llvm-project/libcxx/utils/ci/run-buildbot-container

## Purpose
Starts an interactive Docker container matching the libc++ Linux buildbot environment.

## Important APIs/Data Structures
MONOREPO_ROOT detection, image read from libcxx_runners.txt, docker pull, docker run with /llvm mount and SYS_PTRACE.

## Control Flow
The script finds the monorepo root, verifies libcxx/utils/ci exists, pulls the pinned runner image, then starts bash in a container with the repo mounted and git safe.directory configured.

## Dependencies
Depends on git, docker, GHCR image from images/libcxx_runners.txt, and Linux container support.

## Integration Points
Used by developers to reproduce run-buildbot jobs locally in CI-like Linux environment.

## Risks
The mounted repo is shared with the host; container user permissions may prevent writes unless docker flags are adjusted manually.

## Test/Build Signals
Signals are successful docker pull/run and availability of a shell where run-buildbot can execute.
