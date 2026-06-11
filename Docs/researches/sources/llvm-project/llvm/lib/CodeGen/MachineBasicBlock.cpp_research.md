# Research: sources/llvm-project/llvm/lib/CodeGen/MachineBasicBlock.cpp

Source group: `group-006288-fe4c3932567e`
Grouped report: `Docs/researches/groups/group-006288-fe4c3932567e_research.md`

## `sources/llvm-project/llvm/lib/CodeGen/MachineBasicBlock.cpp`
- Purpose: this is the core implementation of machine basic block behavior: symbol creation, printing, CFG edge management, live-in/live-out handling, instruction list callbacks, block splitting, critical-edge splitting, branch/terminator maintenance, and localized liveness queries.
- Important symbols/config: `PrintSlotIndexes` controls MIR print annotation; `getSymbol/getEHContSymbol/getEndSymbol` synthesize MC labels; printing is split across `print`, `printName`, and `printAsOperand`. CFG mutation APIs include `addSuccessor`, `removeSuccessor`, `replaceSuccessor`, `transferSuccessorsAndUpdatePHIs`, `updateTerminator`, `splitAt`, and the two `SplitCriticalEdge` overloads.
- Dependencies/integration: this file sits at the center of CodeGen, interacting with `MachineFunction`, `MachineInstr`, `MachineRegisterInfo`, `TargetInstrInfo`, `TargetRegisterInfo`, `LiveIntervals`, `LiveVariables`, `SlotIndexes`, `MachineLoopInfo`, `MachineDomTreeUpdater`, and jump-table metadata. The nested `SlotIndexUpdateDelegate` bridges CFG/instruction mutation with slot-index maintenance.
- Risks/study notes: many operations have delicate cross-analysis update requirements. `SplitCriticalEdge` is especially dense: it rewrites branches, successors, PHIs, live-ins, LiveVariables, LiveIntervals, SlotIndexes, dominator info, and loop info, so this is a high-value study target for understanding Machine IR consistency invariants. `getSuccProbability` has special handling for “unknown” probabilities, and `setSuccProbability` is a no-op when probability tracking is disabled, which affects passes like MIR sample profile loading.
