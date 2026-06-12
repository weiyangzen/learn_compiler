# Research: sources/llvm-project/flang/include/flang/Optimizer/OpenMP/Passes.td

## Purpose
`OpenMP/Passes.td` defines Flang OpenMP transformation passes for map finalization, privatized-symbol mapping, unreachable target deletion, host/device function filtering, `DO CONCURRENT` conversion, nontemporal lowering, workshare/workdistribute lowering, generic loop conversion, SIMD-only filtering, and automap target data insertion.

## Important APIs/data structures
Passes include `MapInfoFinalizationPass`, `MapsForPrivatizedSymbolsPass`, `DeleteUnreachableTargetsPass`, `FunctionFilteringPass`, `DoConcurrentConversionPass`, `LowerNontemporalPass`, `LowerWorkshare`, `LowerWorkdistribute`, `GenericLoopConversionPass`, `SimdOnlyPass`, and `AutomapToTargetDataPass`. `DoConcurrentConversionPass` has a `map-to` option using `flangomp::DoConcurrentMappingKind`.

## Control flow
TableGen emits pass declarations and options. In pipelines, these passes progressively normalize OpenMP IR: descriptor map info is expanded, extra maps are created for privatized descriptor uses, unreachable target regions are removed, device compilation filters host functions, loops and worksharing constructs are lowered, and AUTOMAP allocation/deallocation sites become target data operations.

## Dependencies
The file includes MLIR pass TableGen support and lists dependent dialects including OpenMP, func, and FIR where needed.

## Integration points
Generated declarations are included by `OpenMP/Passes.h` and used by FIR/OpenMP pass pipeline construction. The pass names are part of the MLIR command-line pipeline contract.

## Risks
OpenMP target and mapping transformations are order-sensitive. Incorrect function filtering can remove needed device code or retain host-only functions. `DO CONCURRENT` mapping is explicitly experimental and requires careful semantic coverage.

## Test/build signals
TableGen generation and pass registration should succeed. IR tests should exercise descriptor map expansion, privatized allocatable mapping, unreachable targets, device filtering, generic loop conversion, SIMD filtering, and AUTOMAP allocation/deallocation handling.
