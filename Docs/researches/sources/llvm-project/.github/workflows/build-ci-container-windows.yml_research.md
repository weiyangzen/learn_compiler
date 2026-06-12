# Research: sources/llvm-project/.github/workflows/build-ci-container-windows.yml

## Purpose
Builds a Windows CI container image and publishes it to GHCR on main-branch pushes.

## Important APIs/data structures
Build job outputs `container-name`, `container-name-tag`, and `container-filename`; push job consumes those outputs and uploads both timestamped and `latest` image tags.

## Control flow
A Windows runner builds the Docker image, saves it as a tar artifact, and a Linux runner downloads the artifact and uses `skopeo copy` to push compressed image tags.

## Dependencies
Uses Docker on `windows-2022`, artifact upload/download actions, `skopeo`, `GITHUB_TOKEN`, and `.github/workflows/containers/github-action-ci-windows`.

## Integration points
Provides the Windows image consumed by LLVM CI and release/premerge Windows jobs.

## Risks
Large Docker tar artifacts can be slow or expire; cross-runner Windows-to-Linux image transfer depends on artifact integrity and `skopeo` support.

## Test/build signals
The Docker build, artifact upload/download, and successful GHCR copy are the build signals.
