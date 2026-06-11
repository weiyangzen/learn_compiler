# Research: sources/llvm-project/llvm/lib/Target/AArch64/AArch64PostCoalescerPass.cpp

Source group: `group-006407-b136207115c3`
Grouped report: `Docs/researches/groups/group-006407-b136207115c3_research.md`

## `sources/llvm-project/llvm/lib/Target/AArch64/AArch64PostCoalescerPass.cpp`
- Purpose: Post-coalescing cleanup for AArch64 streaming-mode barrier pseudos after register coalescing/live-interval construction.
- Important symbols: `runAArch64PostCoalescer`, `AArch64PostCoalescerLegacy`, `AArch64PostCoalescerPass`. Recognized opcodes are `COALESCER_BARRIER_FPR16/32/64/128`.
- Dependencies: Requires `AArch64FunctionInfo::hasStreamingModeChanges()`, `MachineRegisterInfo`, and mutable `LiveIntervals`.
- Integration role: Replaces barrier destination registers with the source register where possible, propagates `undef`, erases the barrier MI, then recomputes the live interval for the surviving virtual register.
- Risks: Explicitly mutates live interval maps; ordering is important (`RemoveMachineInstrFromMaps` before erase, then recompute). Scope is narrow to streaming-mode barrier pseudos.
- Study notes: This is a targeted post-RA/MI maintenance pass rather than a general optimization; understanding the barrier-producing pass is necessary to see why these pseudos survive until here.
