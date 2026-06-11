# Research: sources/llvm-project/llvm/include/llvm/Transforms/Utils/SplitModule.h

Source group: `group-006247-7a5b6a7e3f2a`
Grouped report: `Docs/researches/groups/group-006247-7a5b6a7e3f2a_research.md`

## `sources/llvm-project/llvm/include/llvm/Transforms/Utils/SplitModule.h`
Purpose: declares `SplitModule`, which partitions a module into `N` linkable pieces and invokes a callback for each piece. Important parameters: `PreserveLocals` and `RoundRobin`, plus the callback-based ownership transfer via `std::unique_ptr<Module>`. Risk/study note: the comment explicitly documents unresolved symbol-visibility subtleties around internal symbols and inline asm, so this utility is not a full semantic shield for all module-splitting cases.
