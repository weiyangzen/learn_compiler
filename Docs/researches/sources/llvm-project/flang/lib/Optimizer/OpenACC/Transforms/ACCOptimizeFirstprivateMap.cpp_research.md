# Research: sources/llvm-project/flang/lib/Optimizer/OpenACC/Transforms/ACCOptimizeFirstprivateMap.cpp

## Purpose
This pass optimizes `acc.firstprivate_map` operations by replacing simple firstprivate references with preloaded values or direct existing mappings. The goal is to avoid runtime copying through global memory for safe, trivial firstprivate variables.

## Important APIs and Data Structures
- `ACCOptimizeFirstprivateMap` derives from generated `ACCOptimizeFirstprivateMapBase`.
- `getEnclosingOffloadRegion`, `isDefinedByDataClause`, `isDefinedInsideRegion`, `mayBeOptionalVariable`, `isRefToTrivialType`, and `hoistLoads` are local decision helpers.
- The pass operates on `acc::FirstprivateMapInitialOp`, `acc::OffloadRegionOpInterface`, FIR load/reference/allocation ops, and `fir::FortranVariableOpInterface`.

## Control Flow
The pass first collects all firstprivate-map initial ops in a function to avoid mutating during traversal. For each operation, if it is inside an offload region and the variable is already defined by a data clause or inside the region, it replaces all `accVar` uses with the original variable and erases the map op. Otherwise it may move the map op before the offload region and run the load-hoisting optimization. Outside offload regions, it applies the same type-restricted optimization directly.

The optimization erases unused map ops, requires the variable to be a `fir.ref` to a trivial type, rejects variables that may be optional, and only succeeds if every use of the mapped value is a `fir.load`; those loads are retargeted to the original variable and moved before the map op.

## Dependencies
The pass depends on FIR operations/types, the Fortran variable interface, OpenACC pass declarations, `FIROpenACCUtils::getOriginalDef`, and OpenACC dialect operations.

## Integration Points
It improves IR before later OpenACC lowering and runtime generation. It relies on FIR declaration metadata to avoid optional-variable null dereferences and on OpenACC data-clause classification to avoid redundant firstprivate mapping inside offload regions.

## Risks
The optimization is deliberately conservative. It misses non-load use patterns and non-trivial reference types. Moving a firstprivate op outside an offload region changes placement and depends on the operation being independent of region-local state. Optional detection falls back to "may be optional" when uncertain, which is safe but can reduce optimization opportunities.

## Test and Build Signals
The pass is built into `FIROpenACCTransforms`. Tests should cover load hoisting for scalar trivial refs, unused firstprivate maps, already mapped variables inside offload regions, region-local definitions, optional variables, heap/pointer/box types, and mixed user sets where not all uses are loads.
