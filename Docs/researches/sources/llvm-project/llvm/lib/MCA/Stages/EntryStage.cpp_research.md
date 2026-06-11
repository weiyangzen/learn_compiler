# Research: sources/llvm-project/llvm/lib/MCA/Stages/EntryStage.cpp

Source group: `group-006364-e5544c64c505`
Grouped report: `Docs/researches/groups/group-006364-e5544c64c505_research.md`

## `sources/llvm-project/llvm/lib/MCA/Stages/EntryStage.cpp`
- Purpose: fetch/source stage that materializes `Instruction` objects from `SourceMgr` and feeds them into the pipeline.
- Important symbols: `getNextInstruction`, `execute`, `cycleStart`, `cycleResume`, `cycleEnd`, `hasWorkToComplete`.
- Dependencies/integration: wraps `SourceRef` into owned `Instruction` instances, stores them in `Instructions`, and reclaims retired ones incrementally.
- Risks/study notes: `peekNext()` provides descriptor/source index while `updateNext()` advances the source manager. Retirement compaction is delayed until at least half the vector is retired.
