# Research: sources/llvm-project/lldb/source/Core/SearchFilter.cpp

## Purpose

`SearchFilter.cpp` implements LLDB search filters used by breakpoint and symbol search machinery to constrain traversal by target, module list, and compile unit list. It also handles serialization/deserialization of filter subclasses for persistent breakpoint/search state.

## Important APIs and Data Structures

- `Searcher` is the callback interface whose `GetDepth()` and `SearchCallback()` drive traversal depth and early-exit behavior.
- `SearchFilter` is the base filter, holding a `TargetSP`, a subclass id, common pass-through predicates, structured-data creation, copy, and generic target/module/CU/function iteration.
- `SearchFilterForUnconstrainedSearches` excludes modules that the target marks as excluded from unconstrained searches.
- `SearchFilterByModule`, `SearchFilterByModuleList`, and `SearchFilterByModuleListAndCU` restrict matches using `FileSpec` and `FileSpecList`.
- Serialization uses subclass keys plus `ModuleList` and `CUList` option names inside `StructuredData::Dictionary` and `StructuredData::Array`.

## Control Flow

`CreateFromStructuredData()` validates the top-level dictionary, maps the subclass name to a `FilterTy`, extracts subclass options, and delegates to the relevant subclass factory. Generic `Search()` seeds a `SymbolContext` with the target and descends according to `Searcher::GetDepth()`: target, module, compile unit, and then function. Module traversal copies the target image list before iterating, and CU traversal parses functions through the module `SymbolFile` before visiting `CompileUnit::ForeachFunction`.

Module-list filters override `Search()` to preselect matching modules before calling the base iteration helpers. The module-plus-CU filter further loops each matching module's compile units and only descends into CUs whose primary file matches `m_cu_spec_list`.

## Dependencies

This file depends on LLDB target/module/symbol abstractions: `Target`, `ModuleList`, `Module`, `SymbolFile`, `CompileUnit`, `Function`, `SymbolContext`, `Address`, `FileSpecList`, `StructuredData`, `Status`, and `Stream`.

## Integration Points

Search filters are consumed by breakpoint resolvers and other `Searcher` implementations that need constrained symbol-context traversal. The structured-data format integrates with breakpoint serialization and deserialization. Target exclusion policy comes from `Target::ModuleIsExcludedForUnconstrainedSearches`.

## Risks

`AddressPasses()` remains a stub for module and module-list filters, so address-only filtering can be broader than the names imply. `DoFunctionIteration()` is also unimplemented, limiting deeper-than-function traversal. File matching uses mixed exact/basename behavior depending on the call path, so changes can affect breakpoint resolution compatibility. Serialization errors are strict and can make old or malformed breakpoint data fail to restore.

## Test/Build Signals

Build signals include successful compilation of Core and Breakpoint code that uses all filter subclasses. Runtime signals include breakpoint restore tests for each serialized filter, module/CU constrained breakpoint resolution, excluded-module unconstrained search behavior, and callback stop/pop propagation through target, module, and CU depths.
