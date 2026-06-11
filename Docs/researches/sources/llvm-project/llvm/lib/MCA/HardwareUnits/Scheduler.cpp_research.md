# Research: sources/llvm-project/llvm/lib/MCA/HardwareUnits/Scheduler.cpp

Source group: `group-006364-e5544c64c505`
Grouped report: `Docs/researches/groups/group-006364-e5544c64c505_research.md`

## `sources/llvm-project/llvm/lib/MCA/HardwareUnits/Scheduler.cpp`
- Purpose: manages out-of-order instruction state transitions (`WaitSet`, `PendingSet`, `ReadySet`, `IssuedSet`) and couples them to resources and LSU dependencies.
- Important symbols: `Scheduler::dispatch`, `select`, `issueInstruction`, `issueInstructionImpl`, `promoteToPendingSet`, `promoteToReadySet`, `updateIssuedSet`, `cycleEvent`, `mustIssueImmediately`.
- Dependencies/integration: delegates structural hazards to `ResourceManager`, memory hazards to `LSUnit`, and instruction-local readiness to `Instruction`. `ExecuteStage` is the main caller.
- Risks/study notes: readiness is split into dispatch-ready, operand-ready, and memory-ready. Zero-latency or must-issue-immediately instructions bypass normal ready-queue behavior. Pressure analysis reuses transient state like `BusyResourceUnits` and `NumDispatchedToThePendingSet`.
