# Research: sources/llvm-project/flang/include/flang/Lower/Support/PrivateReductionUtils.h

## Purpose
`PrivateReductionUtils.h` declares shared helpers for generating OpenMP privatization and reduction initialization/cleanup regions.

## Important APIs/Data Structures
- `DeclOperationKind` distinguishes private/local, firstprivate/local initialization, and reduction declarations.
- `isPrivatization` and `isReduction` classify declaration kinds.
- `populateByRefInitAndCleanupRegions` fills init and cleanup regions for by-reference privatizer/reduction declarations.
- `getShapeShift` builds a `fir::ShapeShiftOp` for boxed arrays with optional lower-bound assumptions.

## Control Flow
The inline classifiers are simple enum checks. Region population and shape-shift creation are declared for implementation elsewhere; callers supply init blocks, allocated private variables, mold values, cleanup regions, and flags controlling lower-bound/default behavior.

## Dependencies
The header uses MLIR location/value/region declarations, FIR builder and shape-shift declarations, semantic symbols, and `AbstractConverter`.

## Integration Points
OpenMP lowering uses these helpers when creating privatization recipes and reduction declarations, especially for arrays and by-reference variables. Reduction processing can call into these utilities for init/cleanup construction.

## Risks
By-reference reduction/private initialization must match variable shape, bounds, allocation, and finalization requirements. Incorrect lower-bound assumptions in `getShapeShift` can generate wrong element addressing.

## Test/Build Signals
Tests should cover private, firstprivate, local, reduction, array reductions, non-default lower bounds, and DO CONCURRENT interactions. Build coverage should catch OpenMP dialect region signature changes.
