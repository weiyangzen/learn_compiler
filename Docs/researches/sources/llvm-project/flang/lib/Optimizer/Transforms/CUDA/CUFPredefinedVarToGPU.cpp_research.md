# Research: sources/llvm-project/flang/lib/Optimizer/Transforms/CUDA/CUFPredefinedVarToGPU.cpp

## Purpose
`CUFPredefinedVarToGPU.cpp` replaces CUDA Fortran predefined variables such as `threadidx`, `blockidx`, `blockdim`, and `griddim` with NVVM GPU special-register operations inside CUDA device/global routines. It removes the FIR declarations and loads for these builtins after their uses have been substituted.

## Important APIs/Data Structures
- `CUFPredefinedVarToGPU` is the generated function pass from `CUFPredefinedVarToGPUBase`.
- `createForAllDimensions` creates X/Y/Z NVVM operations and optionally adds one to convert zero-based hardware IDs to CUDA Fortran's one-based `threadidx` and `blockidx`.
- `mangleBuiltin` constructs the uniqued Fortran builtin symbol names under `__fortran_builtins`.
- `processDeclareOp` identifies builtin `fir.declare` operations by `uniq_name`.
- `processCoordinateOp` rewrites loads from fields 0, 1, and 2 of the builtin record-like variable.

## Control Flow
The pass runs on a `func.func`, skips empty bodies, and checks the CUF procedure attribute. Only device, global, grid-global, and host-device procedures are processed. At the start of the entry block it emits a constant one, then creates vectors for thread IDs, block IDs, grid dimensions, and block dimensions. It walks `fir.declare` ops and, for each matching builtin name, visits coordinate uses, replaces loads of x/y/z fields with the generated GPU values, and records obsolete coordinate, declare, and defining allocation/address operations for erasure.

## Dependencies
The transform depends on FIR declaration and coordinate ops, CUF procedure attributes, and MLIR NVVM dialect ops such as `ThreadIdXOp`, `BlockIdXOp`, `GridDimXOp`, and `BlockDimXOp`. It also uses arithmetic add operations for one-based ID adjustment.

## Integration Points
This pass bridges CUDA Fortran frontend builtins into GPU/NVVM lowering. It must run while builtin variables are still represented as `fir.declare` plus `fir.coordinate_of` plus `fir.load`, and before NVVM lowering expects direct special-register operations.

## Risks
The code asserts that coordinate ops have exactly one field index and that coordinate result users are only `fir.load`; unexpected FIR shapes will crash in assertions. Erasure is collected manually, so duplicated entries or users outside the expected pattern could invalidate operations. `threadidx` and `blockidx` are incremented by one, while `blockdim` and `griddim` are not; this convention must remain aligned with CUDA Fortran semantics.

## Test/Build Signals
Pass tests should check x/y/z loads for each predefined variable in device/global routines and verify they become NVVM ops, with one-based adjustment only for IDs. Negative tests should show non-CUDA host functions are unchanged. Build signals include NVVM dialect availability and successful erasure without verifier failures.
