# Research: sources/llvm-project/llvm/lib/SandboxIR/Tracker.cpp

Source group: `group-006378-b99d0466a99f`
Grouped report: `Docs/researches/groups/group-006378-b99d0466a99f_research.md`

## `sources/llvm-project/llvm/lib/SandboxIR/Tracker.cpp`
- Purpose: provides reversible change tracking for SandboxIR edits, plus debug-only IR snapshot checking.
- Important symbols: `IRSnapshotChecker`, `Tracker::save/revert/accept`, change records such as `PHIRemoveIncoming`, `PHIAddIncoming`, `EraseFromParent`, `RemoveFromParent`, `MoveInstr`, `InsertIntoBB`, `CreateAndInsertInst`, `SwitchAddCase`, `SwitchRemoveCase`, `CatchSwitchAddHandler`, `ShuffleVectorSetMask`, `CmpSwapOperands`.
- Dependencies: depends on LLVM structural hashing, LLVM IR mutation APIs, and SandboxIR instruction/value wrappers; many revert paths call back into SandboxIR mutators.
- Integration role: this is the transactional backbone behind `Ctx.getTracker().emplaceIfTracking<...>()`, enabling pass experimentation with later rollback or acceptance.
- Risks: correctness depends on every mutating wrapper recording the right change object; revert logic is re-entrant and assumes tracker state suppresses accidental re-recording; `accept()` finalizes all pending changes and clears every snapshot rather than committing nested scopes independently.
- Study notes: `EraseFromParent` preserves detached instructions by removing them from blocks and dropping references, only calling `deleteValue()` on accept; snapshot diffing is only active in debug builds with `EXPENSIVE_CHECKS`.
