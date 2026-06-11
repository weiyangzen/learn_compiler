# Research: sources/llvm-project/llvm/include/llvm/Transforms/Utils/LockstepReverseIterator.h

Source group: `group-006246-7bfbddad1351`
Grouped report: `Docs/researches/groups/group-006246-7bfbddad1351_research.md`

## `sources/llvm-project/llvm/include/llvm/Transforms/Utils/LockstepReverseIterator.h`
- Purpose: templated iterator for walking multiple blocks in reverse instruction order in lockstep, optionally tolerating uneven block lengths.
- Important symbols/config: `LockstepReverseIterator<EarlyFailure>`, `NoActiveBlocksOption`, `ActiveBlocksOption`, `reset`, `isValid`, `operator*`, `getActiveBlocks`, `restrictToBlocks`, `operator--`, `operator++`.
- Dependencies/integration: depends on `BasicBlock`, `Instruction`, `SmallSetVector`; suitable for pattern matching or block comparison across structurally similar regions.
- Risks/study notes: `EarlyFailure=true` and `false` materially change semantics and available APIs; iterator skips terminators by starting at first non-terminator predecessor of the terminator.
