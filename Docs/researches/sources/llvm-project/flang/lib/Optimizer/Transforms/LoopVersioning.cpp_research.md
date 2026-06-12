# Research: sources/llvm-project/flang/lib/Optimizer/Transforms/LoopVersioning.cpp

## Purpose
`LoopVersioning.cpp` duplicates selected `fir.do_loop` operations over assumed-shape arrays so one version can assume unit element stride and use flattened one-dimensional indexing, while the fallback version preserves the original generic descriptor-based indexing. The optimization is intended to expose simpler address arithmetic and vectorization opportunities.

## Important APIs/Data Structures
- `LoopVersioningPass` is the generated function pass.
- `ArgInfo` stores the array value, element size, rank, and `fir.box_dims` ops for each dimension.
- `ArgsUsageInLoop` records transformable argument uses and non-transformable uses per loop.
- `getRankAndElementSize` filters supported trivial element arrays and obtains aligned element size from `DataLayout`.
- `normaliseVal` follows `fir.declare`, `fir.pack_array`, and continuity-preserving `fir.rebox`.
- `getIndex` converts `fir.array_coor` Fortran indices to zero-based coordinates using shape lower bounds or default lower bound one.

## Control Flow
The pass first scans function arguments for non-optional assumed-shape arrays whose lowest dimension has unknown extent and whose element type has a supported size. It walks `fir.do_loop` operations, looking only at immediately nested `fir.array_coor` and `fir.coordinate_of` uses of those arguments. Sliced arrays, non-dominating operands, unsupported ranks/types, and other problematic uses are recorded as non-transformable and propagated to parent loops. It then removes redundant descendant-loop transformations when an ancestor already covers an argument. For each loop of interest, it inserts a `fir.if` before the loop whose condition checks every relevant array's lowest-dimension byte stride equals the element size. The then branch contains a cloned loop where matching coordinate operations are rewritten to index a flattened `!fir.box<!fir.array<?xT>>` through `fir.box_addr`; the else branch contains the original loop.

## Dependencies
The pass depends on FIR builders, boxes, inquiry/runtime helpers, data layout support, FIR array coordinate/box dimension/rebox/declare/pack ops, dominance analysis, MLIR region utilities, and Fortran CFI rank limits.

## Integration Points
This optimization runs while loops and array descriptor operations are still represented in FIR. It creates runtime stride checks with `fir.box_dims`, structured `fir.if`, cloned `fir.do_loop`, and new `fir.coordinate_of` operations. Later lowering and optimization can simplify/vectorize the flattened then-branch and retain correctness through the fallback else-branch.

## Risks
Code size can grow substantially because loops are duplicated. The transform only supports trivial element types and no sliced array uses. Correctness depends on lower-bound recovery for `fir.array_coor`; the code deliberately avoids reading lower bounds from boxes because they may be incorrect in FIR lowering. Flattening assumes element size is a power of two when converting byte-scaled higher-dimension offsets back to element indices. Loop result forwarding through `fir.if` must match cloned/original result types exactly.

## Test/Build Signals
Tests should cover a transformable assumed-shape array loop, multi-dimensional flattening, lower bounds from `fir.shape_shift`/`fir.shift`, nested loops where only the ancestor is versioned, rejection of optional arguments and slices, rebox continuity handling, and result-yielding loops. Build signals include required data-layout availability and verifier success for the generated `fir.if` with cloned and original loops.
