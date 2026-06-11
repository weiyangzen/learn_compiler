# Research: sources/llvm-project/llvm/lib/ExecutionEngine/Orc/EPCDynamicLibrarySearchGenerator.cpp

Source group: `group-006335-7e775b2e22d8`
Grouped report: `Docs/researches/groups/group-006335-7e775b2e22d8_research.md`

## `sources/llvm-project/llvm/lib/ExecutionEngine/Orc/EPCDynamicLibrarySearchGenerator.cpp`
Provides a `DefinitionGenerator` that resolves missing JIT symbols by querying a dynamic library through `DylibManager` / EPC rather than local `sys::DynamicLibrary`. The main flow is `Load` -> `tryToGenerate` -> async `lookupSymbolsAsync` -> `addAbsolutes`, with optional filtering via `SymbolPredicate Allow` and optional custom insertion via `AddAbsoluteSymbolsFn`; if the handle is absent it can synthesize allowed names as null absolute symbols. Integration role is “process/remote dylib fallback” for symbol lookup in an `ExecutionSession`; study the async callback carefully, since required-vs-weak symbol handling and the null-handle behavior materially affect how unresolved symbols surface.
