# Research: sources/llvm-project/.github/workflows/sycl-tests.yml

## Purpose
Runs SYCL tests for pull requests touching SYCL-related paths.

## Important APIs/data structures
Single `check_sycl` job with per-ref concurrency and ccache.

## Control flow
The job checks out sources, configures the SYCL test build, uses ccache, and runs the SYCL check target.

## Dependencies
Depends on ccache-action, CMake/Ninja, SYCL toolchain support, and relevant runners.

## Integration points
Provides targeted validation for SYCL integration without requiring every PR to run the tests.

## Risks
SYCL environment availability and path filters are main coverage risks.

## Test/build signals
Build and test command success is the signal.
