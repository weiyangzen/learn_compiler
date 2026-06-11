# Research: sources/llvm-project/llvm/include/llvm/ExecutionEngine/Orc/EPCDynamicLibrarySearchGenerator.h

Source group: `group-006191-62c55a52dfc3`
Grouped report: `Docs/researches/groups/group-006191-62c55a52dfc3_research.md`

## `sources/llvm-project/llvm/include/llvm/ExecutionEngine/Orc/EPCDynamicLibrarySearchGenerator.h`
Provides `EPCDynamicLibrarySearchGenerator`, a `DefinitionGenerator` that resolves missing symbols by loading/searching real dynamic libraries via `DylibManager`, then injecting the results as absolute symbols. Important surfaces are `Load`, `GetForTargetProcess`, the two constructor modes (real library handle or “resolve allowed symbols to null”), `SymbolPredicate`, `AddAbsoluteSymbolsFn`, and `tryToGenerate`; dependencies are ORC core, `DylibManager`, and `absoluteSymbols`-style symbol insertion. Risks are semantic rather than mechanical: lookup visibility is filtered by `Allow`, null-resolution mode intentionally differs from standard “symbol not found” behavior, and repeated generation correctness depends on how symbols are added to the target `JITDylib`.
