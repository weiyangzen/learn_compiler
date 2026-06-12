# Research: sources/llvm-project/lldb/include/lldb/Core/SearchFilter.h

## Purpose
Defines LLDB's symbol-context search filtering framework. `Searcher` supplies a desired `lldb::SearchDepth` and callback, while `SearchFilter` and subclasses walk target/module/compile-unit/function space and decide which objects pass.

## Important APIs/Data Structures
Key APIs include `Searcher::SearchCallback`, `SearchFilter::Search`, `SearchInModuleList`, `ModulePasses`, `AddressPasses`, `CompUnitPasses`, `FunctionPasses`, `GetFilterRequiredItems`, and structured-data serialization helpers. Filter variants include unconstrained, exception, module, module-list, and module-list-plus-compile-unit filters.

## Control Flow
Clients create a filter for a target, pass in a `Searcher`, then search iteration descends until the searcher's requested depth is reached. Callback return values stop, continue, or pop one traversal level. Subclasses narrow traversal by module specs, module lists, compile-unit lists, or language.

## Dependencies
Uses `FileSpecList`, `StructuredData`, `FileSpec`, LLDB shared pointers, `Target`, `ModuleList`, `SymbolContext`, `Address`, and `Stream`.

## Integration Points
Breakpoint and symbol lookup code can use these filters to constrain searches and serialize filters into breakpoint state.

## Risks
Filtering at a shallower depth than callbacks expect requires callback-side `AddressPasses` checks. Serialization names and enum mappings must stay stable.

## Test/Build Signals
Build signals are successful inclusion with LLDB Core types and matching subclass definitions. Behavioral tests should cover module, compile-unit, language, copy, and serialization round trips.
