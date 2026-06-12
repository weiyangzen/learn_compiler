# Research: sources/llvm-project/flang-rt/lib/runtime/inquiry.cpp

## Purpose
Implements runtime support for array inquiry intrinsics such as `LBOUND`, `UBOUND`, `SIZE`, and `SHAPE`.

## Important APIs/Data Structures
Defines `RawStoreIntegerAt<KIND>` for kind-specific integer writes. Exports `LboundDim`, `Ubound`, `Size`, `SizeDim`, `Shape`, and `Lbound` runtime entry points.

## Control Flow
Scalar inquiry functions compute a specific dimension's lower bound, extent, or size from the descriptor. Array-valued inquiries loop over rank and store kind-specific integer results using raw storage helpers. Assumed-rank or scalar cases are normalized according to descriptor rank and source location checks.

## Dependencies
Uses descriptor metadata, runtime copy/store helpers, `Terminator`, tools, and standard algorithms.

## Integration Points
Frontend lowering of inquiry intrinsics calls these extern "C" runtime symbols when compile-time folding is not possible. Results are written into caller-provided storage or descriptors.

## Risks
Fortran dimension numbering is one-based while descriptor dimensions are zero-based. Integer kind storage must not overrun result storage. Rank-zero and assumed-rank behavior are easy edge cases.

## Test/Build Signals
Tests should cover arrays with nonunit lower bounds, rank zero, each result integer kind, `DIM=` and non-`DIM` forms, and large extents that stress integer conversion.
