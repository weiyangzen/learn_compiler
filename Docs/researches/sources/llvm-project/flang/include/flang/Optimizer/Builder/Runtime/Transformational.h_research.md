# Research: sources/llvm-project/flang/include/flang/Optimizer/Builder/Runtime/Transformational.h

## Purpose

`Transformational.h` declares FIR builder helpers that generate calls to the Fortran runtime for transformational intrinsics. It is a public lowering boundary between FIR/HLFIR generation and runtime entry points for array-producing or shape-transforming intrinsics.

## Important APIs and Data Structures

The file declares `fir::runtime::gen*` functions taking `fir::FirOpBuilder`, `mlir::Location`, and `mlir::Value` boxes/scalars. Covered intrinsics include Bessel sequences, `CSHIFT`, `EOSHIFT`, `MATMUL`, `PACK`, `RESHAPE`, `SPREAD`, `TRANSPOSE`, `UNPACK`, and shallow copy support. `fir::ExtendedValue` and `fir::FirOpBuilder` are forward declared; runtime results are represented through descriptor-like `mlir::Value` boxes.

## Control Flow

There is no implementation control flow in this header. Callers prepare result, operand, shape, dimension, and optional argument boxes, then dispatch to the matching helper. Variants such as `genCshiftVector`, `genEoshiftVector`, `genBesselJnX0`, and `genMatmulTranspose` encode specialized runtime paths.

## Dependencies

The header depends on MLIR func operation declarations and on FIR builder classes supplied elsewhere. It assumes the caller has already lowered Fortran entities to MLIR values compatible with runtime descriptors.

## Integration Points

Lowering code for transformational intrinsics includes this header to materialize runtime calls. It integrates with FIR descriptor construction, the Fortran runtime ABI, and any passes that later lower FIR calls to LLVM.

## Risks

The API is positional and box-heavy, so swapped operands or mismatched descriptor element types can silently produce wrong runtime calls. Specialized variants must stay consistent with runtime symbol names and intrinsic semantics. Optional arguments represented by boxes need a shared absent/null convention with callers.

## Test/Build Signals

Build signals include successful compilation of lowering units that include the declarations and successful linkage against matching runtime-call implementations. Test signals include FIR/HLFIR tests for each intrinsic variant and end-to-end Fortran programs checking array shape, bounds, optional arguments, and edge cases such as zero Bessel arguments.
