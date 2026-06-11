# Research: sources/llvm-project/llvm/include/llvm/Transforms/Utils/Evaluator.h

Source group: `group-006246-7bfbddad1351`
Grouped report: `Docs/researches/groups/group-006246-7bfbddad1351_research.md`

## `sources/llvm-project/llvm/include/llvm/Transforms/Utils/Evaluator.h`
- Purpose: interpreter-like evaluator for LLVM IR functions that resolves SSA values to constants and tracks global memory mutations.
- Important symbols: `Evaluator::EvaluateFunction`, `getMutatedInitializers`, `getInvariants`; internal `MutableValue` / `MutableAggregate` model mutable aggregate state efficiently.
- Dependencies/integration: uses `DataLayout`, `TargetLibraryInfo`, `CallBase`, `GlobalVariable`, constant folding, temporary globals for allocas, and a call/value stack.
- Risks/study notes: object is single-use after failure per comment; destructor nulls leaked alloca addresses if users remain, treating those cases as undefined behavior; only mutations to globals are externally surfaced.
