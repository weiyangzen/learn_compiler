# Research: sources/llvm-project/llvm/include/llvm/Transforms/Utils/CallGraphUpdater.h

Source group: `group-006246-7bfbddad1351`
Grouped report: `Docs/researches/groups/group-006246-7bfbddad1351_research.md`

## `sources/llvm-project/llvm/include/llvm/Transforms/Utils/CallGraphUpdater.h`
- Purpose: adapter that hides differences between old call graph handling and new `LazyCallGraph`-based CGSCC infrastructure.
- Important symbols: lifecycle methods `initialize`, `finalize`, plus mutation helpers `removeFunction`, `reanalyzeFunction`, `registerOutlinedFunction`, `replaceFunctionWith`.
- Dependencies/integration: stores pointers to `LazyCallGraph`, SCC, CGSCC/FAM managers, and update result objects; destructor auto-calls `finalize()`.
- Risks/study notes: dead functions in COMDATs are tracked separately because removal legality depends on whole-COMDAT fate; because cleanup happens lazily/finally, misordered lifetime or forgotten initialization can produce partial updates.
