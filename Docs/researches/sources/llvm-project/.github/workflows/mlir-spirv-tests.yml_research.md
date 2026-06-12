# Research: sources/llvm-project/.github/workflows/mlir-spirv-tests.yml

## Purpose
Runs MLIR SPIR-V tests for relevant PR changes or manual dispatch.

## Important APIs/data structures
Single `check_spirv` job with ccache and a build/test command.

## Control flow
The job checks out sources, sets up ccache, configures/builds the relevant MLIR SPIR-V targets, and runs tests.

## Dependencies
Depends on CMake/Ninja, ccache-action, MLIR SPIR-V build targets, and appropriate runners.

## Integration points
Provides focused validation for MLIR's SPIR-V dialect/lowering stack.

## Risks
Target selection may not cover all SPIR-V interactions; cache/toolchain issues can dominate failures.

## Test/build signals
Build and test command success is the signal.
