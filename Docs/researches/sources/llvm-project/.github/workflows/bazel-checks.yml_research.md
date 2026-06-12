# Research: sources/llvm-project/.github/workflows/bazel-checks.yml

## Purpose
Runs Bazel formatting and Bazel build/test checks for changes under `utils/bazel`.

## Important APIs/data structures
Workflow triggers on push to `main` and pull requests touching the workflow or Bazel support paths. Jobs are `buildifier` and `bazel-build`.

## Control flow
The first job installs Buildifier and checks formatting for BUILD, `.bzl`, and `.bazel` files. The second installs Bazelisk and system libraries, then runs `bazelisk test --config=ci` over LLVM Bazel targets with remote cache settings.

## Dependencies
Uses checkout, Buildifier v8.2.1, Bazelisk v1.27.0, apt packages `libmpfr-dev`, `libpfm4-dev`, `m4`, `libedit-dev`, and GCS cache credentials on LLVM premerge runners.

## Integration points
Protects the Bazel overlay in `utils/bazel` and complements the main CMake/Ninja CI with Bazel-specific validation.

## Risks
Network downloads and remote cache credentials are external failure points; `find` glob breadth means unexpected files may enter formatting checks.

## Test/build signals
Success is signaled by Buildifier check mode and `bazelisk test` completion on `llvm-premerge-linux-runners`.
