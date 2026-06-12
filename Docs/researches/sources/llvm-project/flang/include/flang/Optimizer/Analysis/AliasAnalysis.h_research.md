# Research: sources/llvm-project/flang/include/flang/Optimizer/Analysis/AliasAnalysis.h

## Purpose
`AliasAnalysis.h` declares FIR-specific alias and mod/ref analysis, including a rich memory-source model for Fortran variables, boxes, globals, dummy arguments, host associations, pointers, targets, and access paths.

## Important APIs/Data Structures
- `AliasAnalysis::SourceKind` classifies allocation, global, argument, host association, indirect, and unknown sources.
- `Attribute` tracks target, pointer, intent-in, Cray pointer, and Cray pointee properties.
- `Source::SourceOrigin` stores the origin symbol/value, instantiation point, and whether the query refers to data or descriptor memory.
- `PathStep` and `AccessPath` model derived-component paths and pointer/allocatable dereferences.
- `Source` stores kind, type, attributes, approximation flags, access path, and internal-procedure capture state.
- Public methods include `alias`, `getModRef`, `getSource`, and `isPointerReference`.

## Control Flow
Alias queries first derive `Source` records for values by walking definitions, distinguishing data access from descriptor access, tracking component/deref paths, and caching symbol tables as needed. `alias(Source, Source, lhs, rhs)` then compares kinds, origins, attributes, approximation, dummy/actual argument rules, and access paths. Mod/ref queries inspect operations or recursively inspect regions according to memory-effect traits.

## Dependencies
The header depends on Flang enum helpers, MLIR alias analysis, attributes, symbol tables, values, LLVM dense maps/pointer unions/small vectors, and Fortran enum sets.

## Integration Points
FIR optimization passes can use this analysis for disambiguation beyond generic MLIR AA. Array section analysis can refine alias answers for HLFIR designates. TBAA generation and memory optimizations rely on the same conceptual distinction between descriptor and data memory.

## Risks
Fortran pointer/target and dummy argument aliasing rules are subtle. The `isData` distinction is critical because a box descriptor and the data it points to can share an origin but represent different memory. Approximate access paths must not produce `MustAlias`.

## Test/Build Signals
Tests should cover allocas, globals, by-ref arguments, host association tuples, pointer/allocatable boxes, derived-type components, Cray pointers, dummy/actual argument alias rules, descriptor-vs-data queries, and mod/ref behavior for calls and regions.
