# Research: sources/llvm-project/.github/workflows/hlsl-test-all.yaml

## Purpose
Reusable workflow that builds DirectXShaderCompiler, LLVM HLSL support, and runs HLSL test targets.

## Important APIs/data structures
Workflow-call inputs include `OffloadTest-branch`, `LLVM-ref`, `SKU`, and `TestTarget`.

## Control flow
The job checks out DXC, LLVM, OffloadTest, and golden images, builds DXC tools, configures LLVM with HLSL and OffloadTest cache files, builds test dependencies, runs LLVM/Clang/HLSL checks, and publishes xUnit results on macOS.

## Dependencies
Depends on Microsoft/DirectXShaderCompiler, llvm/offload-test-suite, llvm/offload-golden-images, CMake, Ninja, sccache cache files, and EnricoMi unit-test publishing action.

## Integration points
Provides end-to-end validation for Clang/LLVM HLSL and DXIL interactions against external reference assets.

## Risks
The checkout uses `inputs.LLVM-branch` while the declared input is `LLVM-ref`, which may cause ref selection bugs; external repositories introduce drift.

## Test/build signals
Ninja targets `check-llvm`, `check-clang`, `check-hlsl-unit`, and the requested test target are the signals.
