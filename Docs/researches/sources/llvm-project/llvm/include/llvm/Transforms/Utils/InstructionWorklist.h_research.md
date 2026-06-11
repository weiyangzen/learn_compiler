# Research: sources/llvm-project/llvm/include/llvm/Transforms/Utils/InstructionWorklist.h

Source group: `group-006246-7bfbddad1351`
Grouped report: `Docs/researches/groups/group-006246-7bfbddad1351_research.md`

## `sources/llvm-project/llvm/include/llvm/Transforms/Utils/InstructionWorklist.h`
- Purpose: worklist container used by InstCombine and similar iterative simplification passes.
- Important symbols: primary queues `Worklist`, `WorklistMap`, reverse-processed `Deferred`; APIs `add`, `push`, `remove`, `removeOne`, `pushUsersToWorkList`, `handleUseCountDecrement`, `zap`.
- Dependencies/integration: depends on `Instruction`, `Value`, LLVM debug logging, and `SmallSetVector`/`DenseMap`.
- Risks/study notes: `add` defers processing order while `push` behaves like a stack; nulling removed slots avoids compaction, so consumers must use provided APIs rather than inspect internals; `zap` asserts full cleanup.
