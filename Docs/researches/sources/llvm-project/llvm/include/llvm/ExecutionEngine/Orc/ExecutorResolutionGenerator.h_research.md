# Research: sources/llvm-project/llvm/include/llvm/ExecutionEngine/Orc/ExecutorResolutionGenerator.h

Source group: `group-006192-45a0cc750acb`
Grouped report: `Docs/researches/groups/group-006192-45a0cc750acb_research.md`

## `sources/llvm-project/llvm/include/llvm/ExecutionEngine/Orc/ExecutorResolutionGenerator.h`
- Purpose: `DefinitionGenerator` that resolves symbols out of an executor-side dylib / target process through `DylibManager`.
- Important symbols: `SymbolPredicate`, `AbsoluteSymbolsFn`, two constructors (explicit resolver handle or default target process), static `Load` / `GetForTargetProcess`, and `tryToGenerate`.
- Dependencies / integration: depends on `ExecutionSession`, `DylibManager`, resolver handles from target process control types, and `absoluteSymbols` materialization. It fills the same niche as `DynamicLibrarySearchGenerator`, but for remote/executor lookup.
- Risks / study notes: policy hooks are intentionally narrow: symbol filtering via `Allow`, materialization via `AbsoluteSymbolsFn`. Behavior when `H` is default-constructed is only inferable from the `.cpp`, so resolver-handle semantics merit follow-up.
