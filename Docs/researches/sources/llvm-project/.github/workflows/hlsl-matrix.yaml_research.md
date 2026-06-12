# Research: sources/llvm-project/.github/workflows/hlsl-matrix.yaml

## Purpose
Top-level HLSL workflow that selects runner matrix entries and delegates actual work to the reusable HLSL test workflow.

## Important APIs/data structures
Defines `HLSL-Tests` matrix over `runs-on` and calls `./.github/workflows/hlsl-test-all.yaml` with `SKU`, `TestTarget`, and `LLVM-ref`.

## Control flow
On manual dispatch or relevant PR changes, each matrix entry invokes the reusable workflow; currently the matrix contains `hlsl-macos` and target `check-hlsl-clang-mtl`.

## Dependencies
Depends on the reusable workflow and HLSL-specific self-hosted runner labels.

## Integration points
Separates HLSL test orchestration from the detailed DXC/LLVM build process.

## Risks
Matrix currently has one SKU and a TODO for target selection; input name mismatch with the callee's `LLVM-ref` use should be watched carefully.

## Test/build signals
Reusable workflow completion is the test signal for this wrapper.
