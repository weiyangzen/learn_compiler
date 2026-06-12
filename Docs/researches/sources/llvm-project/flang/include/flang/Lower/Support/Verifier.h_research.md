# Research: sources/llvm-project/flang/include/flang/Lower/Support/Verifier.h

## Purpose
`Verifier.h` provides a small MLIR pass wrapper that verifies the output of the lowering bridge.

## Important APIs/Data Structures
- `VerifierPass` derives from `mlir::PassWrapper<VerifierPass, mlir::OperationPass<>>`.
- `runOnOperation` calls `mlir::verify` on the current operation, signals pass failure on error, and marks analyses preserved.

## Control Flow
The pass runs MLIR verification for the current operation. On failure it calls `signalPassFailure`; otherwise, it preserves all analyses because it does not mutate IR.

## Dependencies
The header depends on MLIR verifier and pass infrastructure.

## Integration Points
Lowering pipelines can insert `VerifierPass` after bridge output to catch invalid FIR/MLIR early without needing a separate pass implementation file.

## Risks
The pass only checks MLIR verifier invariants; it does not validate Fortran semantic correctness beyond encoded IR constraints. Running it in performance-sensitive pipelines adds verification cost.

## Test/Build Signals
Build coverage confirms pass-wrapper compatibility. Pipeline tests can intentionally produce invalid IR to verify pass failure behavior, though most coverage is indirect through regular lowering verification.
