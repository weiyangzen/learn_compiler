# Research: sources/llvm-project/.github/workflows/ci-post-commit-analyzer.yml

## Purpose
Builds enough Clang/LLVM state to run the Clang static analyzer over release-branch or scheduled code.

## Important APIs/data structures
Single `post-commit-analyzer` job with `LLVM_VERSION=18`, running inside `ghcr.io/llvm/ci-ubuntu-24.04:latest`.

## Control flow
The job checks out source, configures a Release clang build with compile commands, builds `libLLVM.so` and `libclang.so`, invokes `ci-post-commit-analyzer-run.py`, generates an HTML index, and uploads analyzer artifacts.

## Dependencies
Uses checkout, ccache-action in sccache mode, CMake, Ninja, clang, scan-build, and the companion Python runner.

## Integration points
Provides scheduled and release-branch static-analysis artifacts without blocking on the normal premerge build matrix.

## Risks
Analyzer workload can be expensive; building broad shared libraries is a coarse proxy for generated-header readiness and can hide target-specific gaps.

## Test/build signals
Successful CMake configure, Ninja build, analyzer run, and artifact upload named `analyzer-results` are the signals.
