# Research: sources/llvm-project/flang/lib/Optimizer/Transforms/LoopInvariantCodeMotion.cpp

## Purpose
`LoopInvariantCodeMotion.cpp` implements Flang-specific LICM for FIR and HLFIR. It hoists pure operations and safely proven read-only load-like operations out of loop-like regions while respecting Fortran optionality, aliasing, and operation movement interfaces.

## Important APIs/Data Structures
- `LoopInvariantCodeMotion` is the generated pass.
- `disableFlangLICM` is a hidden command-line kill switch.
- `isNonOptionalScalar` proves a memory location is a scalar Fortran object that must be present.
- `isSafeToHoistLoad` combines alias checks, trip-count reasoning, and scalar-presence reasoning.
- `canHoistLoad` interprets MLIR memory effects and extracts read locations.
- `collectNestedRegions` gathers nested regions for optional nested-region hoisting modes.
- The pass uses `fir::canMoveOutOf`, `fir::canMoveFromDescendant`, `fir::isPure`, and FIR alias analysis.

## Control Flow
The pass registers FIR alias analysis, then walks all `LoopLikeOpInterface` operations. For each loop, it checks whether operations may move out of the loop and into the parent. It calls `moveLoopInvariantCode` over the loop regions with callbacks that require values to be defined outside the loop, operations to satisfy FIR movement constraints, and the operation to be pure or a safe read. Depending on `hoistFromNestedRegions`, it may also collect non-loop nested regions and hoist invariant operations from inside constructs such as `scf.if`; in cheap mode only `fir.convert` is considered, while aggressive mode considers all safe candidates.

## Dependencies
The file depends on Flang alias analysis, FIR movement interfaces, FIR and HLFIR variable interfaces, CUF ops for movement restrictions, MLIR loop-like and memory-effect interfaces, `moveLoopInvariantCode` utilities, and LLVM debug logging.

## Integration Points
The pass is designed for FIR/HLFIR pipelines where generic LICM needs Fortran-specific legality. It improves later CSE and parallelization by hoisting invariant conversions and safe loads, but defers to operation movement interfaces for regions such as OpenMP wrappers or CUDA kernels.

## Risks
Hoisting loads is only safe when alias analysis proves the loop does not modify the read location and either the load is unconditionally executed in a nonzero-trip loop or the accessed location is always valid. Optional arguments, array element references, and views through unknown operations are intentionally conservative. Nested-region hoisting treats loads as maybe conditionally executed, so trip-count proof is disabled there. Movement through intermediate operations must respect all nested operation restrictions.

## Test/Build Signals
Tests should cover pure op hoisting, safe scalar load hoisting, prevention for optional or array element loads, alias-modified locations, nested `scf.if` cheap/aggressive modes, recursive speculatable operations, and movement-blocking CUDA/OpenMP-like regions. Build signals include alias-analysis registration and successful verifier output after operations move across region boundaries.
