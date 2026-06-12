# Research: sources/llvm-project/flang/lib/Optimizer/Transforms/ArrayValueCopy.cpp

## Purpose
`ArrayValueCopy.cpp` lowers FIR array value semantics into explicit memory references, loads, stores, temporaries, and copy-in/copy-out loops. It preserves Fortran array assignment semantics by detecting aliasing and loop-carried conflicts between `fir.array_load`, `fir.array_fetch`, `fir.array_update`, `fir.array_modify`, `fir.array_access`, `fir.array_amend`, and `fir.array_merge_store`.

## Important APIs/Data Structures
The main pass is `ArrayValueCopyConverter`, exposed by `fir::createArrayValueCopyPass`. Conflict analysis is in `ArrayCopyAnalysisBase`, with optimized and unoptimized analysis wrappers. Important state includes `conflicts`, `useMap`, `loadMapSets`, and `amendAccesses`. `ReachCollector` traces value reachability through loops, ifs, branches, block arguments, stores, array ops, and calls. Conversion classes include `ArrayFetchConversion`, `ArrayUpdateConversion`, `ArrayModifyConversion`, `ArrayAccessConversion`, `ArrayAmendConversion`, `ArrayLoadConversion`, and `ArrayMergeStoreConversion`.

## Control Flow
The pass first obtains either optimized or unoptimized analysis. Phase 1 partially converts array fetch/update/modify/access/amend operations into coordinate operations, scalar loads/stores, optional temporaries, and copy loops. If analysis reports a conflict, updates are materialized through an allocated temporary with copy-in and copy-out; otherwise updates happen in place. Phase 2 removes remaining `fir.array_load` by replacing them with `fir.undefined` and erases `fir.array_merge_store`, because all semantic effects have been materialized.

## Dependencies
The file depends on FIR builders, box values, factory helpers, runtime derived-type initialization/destruction, FIR context utilities, SCF, control-flow branch ops, dialect conversion, and LLVM debug support. It relies on FIR shape, slice, box, coordinate, allocation, and character/derived-type utilities.

## Integration Points
This pass is a key FIR lowering step between high-level array value form and later scalar/memory-oriented FIR transformations. It uses Fortran variable attributes to reduce copies when `optimizeConflicts` is enabled, emits runtime calls for derived types with allocatable components, and generates FIR loop nests and coordinate operations that later passes can lower normally.

## Risks
The analysis is conservative and structurally sensitive. Comments call out temporary reliance on `array_amend` placement inside `do_loop`, incomplete control-flow interface use, and structural loop-region checks. Unsupported cases can fatal or TODO, including optional array-load shapes, dynamic-size element copying, unhandled dynamic type parameters, array_update on references, unexpected reached operations, and multiple merge stores per array load. Copy-in/copy-out can introduce substantial runtime cost, and optimized conflict removal depends on correct FIR attributes.

## Test/Build Signals
Tests should cover conflict and no-conflict assignments, pointer/target attribute cases, disjoint slice ranges, scalar-to-array updates, array_modify reference semantics, branch and loop-carried uses, character arrays with dynamic length, boxed arrays, assumed-size handling, derived types with allocatable members, host-associated internal calls, and failure diagnostics for unsupported parallel merge stores. Build coverage requires FIRBuilder, FIR runtime derived helpers, SCF/control-flow dialects, and dialect conversion.
