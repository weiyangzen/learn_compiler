# Research: sources/llvm-project/llvm/include/llvm/ExecutionEngine/Orc/TargetProcess/LibraryResolver.h

Source group: `group-006193-18a95d7e13c3`
Grouped report: `Docs/researches/groups/group-006193-18a95d7e13c3_research.md`

## `sources/llvm-project/llvm/include/llvm/ExecutionEngine/Orc/TargetProcess/LibraryResolver.h`
Purpose: implements high-level shared-library symbol resolution across user/system search spaces with state tracking and Bloom-filter acceleration. Important symbols/config: `LibState`, `LibraryInfo`, `LibraryManager`, `SearchPolicy`, `SymbolEnumeratorOptions`, `LibraryResolver::SymbolQuery`, and `LibraryResolutionDriver` define the search model. Dependencies/integration: built atop `LibraryScanner`, `SymbolFilter`, object-file enumeration, and path-kind/state policy. Risks/study notes: thread safety is handled with `shared_mutex` plus atomics, but `FilteredView` stores iterators obtained under a lock that is released before iteration, so container mutation after `getView` could invalidate the view.
