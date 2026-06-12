# Research: sources/llvm-project/.github/workflows/spirv-tests.yml

## Purpose
Runs SPIR-V tests for relevant pull requests.

## Important APIs/data structures
Single `check_spirv` job with ccache and concurrency per ref.

## Control flow
The job checks out/configures the relevant LLVM SPIR-V test environment, uses ccache, builds, and runs the SPIR-V checks.

## Dependencies
Depends on ccache-action, CMake/Ninja, and SPIR-V-related LLVM targets/tests.

## Integration points
Focused validation for SPIR-V support outside the broader premerge matrix.

## Risks
Workflow path filters and target selection define coverage; self-hosted cache/toolchain issues can affect reliability.

## Test/build signals
Build and test command success is the signal.
