# Research: sources/llvm-project/libcxx/utils/ci/docker/docker-compose.yml

## Purpose
Describes Docker images used for libc++ CI Linux and Android builders.

## Important APIs/Data Structures
Services libcxx-linux-builder-base, libcxx-linux-builder, libcxx-android-builder; image names ghcr.io/llvm/...; build args for GCC/LLVM/GitHub runner/Android prebuilts.

## Control Flow
docker compose build uses the monorepo root context and specified Dockerfiles, passing pinned toolchain/image args.

## Dependencies
Depends on Docker Compose, referenced Dockerfiles, GitHub Container Registry, and monorepo layout.

## Integration Points
Used to rebuild CI images referenced by images/*.txt and run-buildbot-container.

## Risks
Pinned base image and Android commits must be updated together with infrastructure. Context path assumes invocation relative to this file.

## Test/Build Signals
Signals are successful docker compose builds and pushed image tags used by runner lists.
