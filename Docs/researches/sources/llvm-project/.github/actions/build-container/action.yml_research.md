# Research: sources/llvm-project/.github/actions/build-container/action.yml

## Purpose

This composite GitHub Action builds a container image with Podman, saves it as a tar artifact, and optionally runs a smoke-test command inside the image.

## Important APIs/Data Structures

Inputs are `tag`, `container-name`, `dockerfile`, `target`, `context`, and `test-command`. The build step emits `container-full-name` through `$GITHUB_OUTPUT`. Image names follow `ghcr.io/$GITHUB_REPOSITORY_OWNER/$container_arch/$INPUT_CONTAINER_NAME:$tag`, where `container_arch` is `arm64v8` for ARM64 runners and `amd64` otherwise.

## Control Flow

The action installs Podman on ARM64 runners, computes a default tag from `git rev-parse --short=12 HEAD` when no tag is provided, builds Podman options from optional inputs, runs `podman build`, saves the image to a sanitized tar filename, uploads `*.tar` as a 14-day artifact, and finally runs an optional test command with `podman run --pull=never --rm -it`.

## Dependencies

It depends on GitHub composite action support, Bash, Git, Podman, `actions/upload-artifact` pinned by SHA, and runner environment variables such as `RUNNER_ARCH`, `GITHUB_REPOSITORY_OWNER`, and `GITHUB_OUTPUT`.

## Integration Points

This action pairs with `.github/actions/push-container/action.yml`, which downloads the saved tar artifacts and pushes images to GHCR. Workflows provide Dockerfile/context/target/test-command inputs and receive the built image name from the build step output.

## Risks

`podman_options` is assembled as a shell string and expanded unquoted, so paths or target names with spaces are not safe. The build step prints the full environment via `env`, which can be noisy and should avoid exposing secrets. The optional test command is run through `bash -x -c`, so callers must treat it as shell code.

## Test/Build Signals

Signals are successful Podman installation on ARM64, successful `podman build`, a saved tar artifact named after the container image, the `container-full-name` output, successful artifact upload, and a passing optional `test-command`.
