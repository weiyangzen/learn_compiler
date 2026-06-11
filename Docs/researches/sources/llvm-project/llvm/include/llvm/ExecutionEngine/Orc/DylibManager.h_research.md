# Research: sources/llvm-project/llvm/include/llvm/ExecutionEngine/Orc/DylibManager.h

Source group: `group-006191-62c55a52dfc3`
Grouped report: `Docs/researches/groups/group-006191-62c55a52dfc3_research.md`

## `sources/llvm-project/llvm/include/llvm/ExecutionEngine/Orc/DylibManager.h`
Abstracts management of real dynamic libraries in the executor process through `loadDylib`, async `lookupSymbolsAsync`, and a synchronous `lookupSymbols` convenience wrapper built on a promise/future. Dependencies are target-process control types, ORC `SymbolLookupSet`, and error utilities; integration role is the executor-side dynamic-library bridge used by generators like `EPCDynamicLibrarySearchGenerator`. Study note: the API preserves weak-vs-required lookup semantics and leaves all platform loading behavior to implementations.
