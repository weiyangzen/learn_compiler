# Research: sources/llvm-project/flang/lib/Lower/OpenMP/DataSharingProcessor.cpp

## Purpose
`DataSharingProcessor.cpp` implements OpenMP data-sharing privatization for Flang lowering. It collects explicit, default, implicit, predetermined, and indirect privatization candidates; performs eager or delayed privatization; emits firstprivate/lastprivate copies; inserts required barriers; and handles deallocation for privatized allocatables.

## Important APIs/Data Structures
- Implements `DataSharingProcessor` constructors, `processStep1`, `processStep2`, `privatizeSymbol`, and private collection/copy helpers.
- `OMPConstructSymbolVisitor` tracks which OpenMP or declaration construct defines a symbol, allowing nested declarations and nested privatizing constructs to be filtered.
- Key sets include `explicitlyPrivatizedSymbols`, `defaultSymbols`, `allPrivatizedSymbols`, `mightHaveReadHostSym`, and `loopIVs`.
- Uses semantic flags such as `OmpPrivate`, `OmpFirstPrivate`, `OmpLastPrivate`, `OmpImplicit`, `OmpPreDetermined`, and `OmpLinear`.

## Control Flow
Construction walks the current PFT evaluation parser node with `OMPConstructSymbolVisitor`. `processStep1` collects symbols from explicit clauses, default clauses, implicit rules, predetermined rules, and indirect references, then privatizes symbols and inserts a barrier if lastprivate updates could race with initialization or host reads. `processStep2` emits lastprivate copy-out unless sections handling is delegated elsewhere, then emits allocatable deallocations either after loop operations or at the current guarded insertion point.

Privatization is either eager or delayed. Eager mode clones host-associated variables and copies firstprivate/local-init values immediately. Delayed mode delegates to `Fortran::lower::privatizeSymbol<mlir::omp::PrivateClauseOp>`, populating OpenMP private-clause operands and deferring init/cleanup region generation.

## Dependencies
The implementation depends on OpenMP clause objects, lowering utilities, FIR/HLFIR builders, host-association support in `AbstractConverter`, symbol maps, semantic OpenMP utilities, parser walking, PFT evaluations, private/reduction support utilities, and MLIR OpenMP loop/section operation types.

## Integration Points
Construct lowering calls `processStep1` before or while creating OpenMP operations and `processStep2` once the operation exists. Loop lowering feeds loop induction variables through `pushLoopIV` so `insertLastPrivateCompare` can update original loop IV symbols on the final iteration. Data-sharing also integrates with `ClauseProcessor` outputs through `mlir::omp::PrivateClauseOps` when delayed privatization is enabled.

## Risks
Nested-region filtering is complex: symbols defined in nested declarations must not be privatized at the enclosing construct, while indirect lastprivate/linear references may force privatization to avoid updating the wrong symbol. Eager cloning has a special workaround for references to boxed arrays, indicating type-shape fragility. Lastprivate support is limited to worksharing loop, simd, taskloop wrapper, and sections special cases; other constructs hit TODO. Barrier insertion depends on correctly tracking whether a lastprivate symbol was firstprivate or may have read host state.

## Test/Build Signals
Tests should cover explicit `private`, `firstprivate`, `lastprivate`, `default(private)`, `default(firstprivate)`, implicit captures, predetermined loop IVs, nested OpenMP/declaration filtering, common blocks, allocatables, delayed privatization operand generation, eager clone/copy behavior, lastprivate loop compare insertion for positive and negative steps, and unsupported lastprivate constructs. Build coverage requires OpenMP dialect loop interfaces and Flang host-association APIs.
