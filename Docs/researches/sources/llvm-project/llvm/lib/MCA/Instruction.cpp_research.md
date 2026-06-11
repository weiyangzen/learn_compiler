# Research: sources/llvm-project/llvm/lib/MCA/Instruction.cpp

Source group: `group-006364-e5544c64c505`
Grouped report: `Docs/researches/groups/group-006364-e5544c64c505_research.md`

## `sources/llvm-project/llvm/lib/MCA/Instruction.cpp`
- Purpose: implements runtime state machines for reads, writes, and instructions as they progress through dispatch, pending, ready, executing, and executed phases.
- Important symbols: `WriteState::onInstructionIssued`, `addUser`, `cycleEvent`; `ReadState::writeStartEvent`, `cycleEvent`; `Instruction::dispatch`, `execute`, `forceExecuted`, `updateDispatched`, `updatePending`, `cycleEvent`, `computeCriticalRegDep`, `reset`.
- Dependencies/integration: driven by `RegisterFile`, `Scheduler`, LSU, and stages; carries per-instruction hazards, latency countdowns, and critical dependency metadata.
- Risks/study notes: `UNKNOWN_CYCLES` and negative cycle counts matter for read-advance and partial-write timing. `reset()` deliberately preserves descriptor-backed nontrivial fields, which is important for instruction recycling.
