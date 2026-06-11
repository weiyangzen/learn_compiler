# Research: sources/llvm-project/llvm/lib/CodeGen/PrologEpilogInserter.cpp

Source group: `group-006298-b9396a13bf40`
Grouped report: `Docs/researches/groups/group-006298-b9396a13bf40_research.md`

## `sources/llvm-project/llvm/lib/CodeGen/PrologEpilogInserter.cpp`
- Purpose: final frame-layout pass after register allocation: computes call-frame info, chooses save/restore blocks, spills callee-saved registers, assigns stack offsets, emits prologue/epilogue code, resolves frame indices, and optionally zeroes call-used registers.
- Important symbols/config: `PEIImpl::run` is the pipeline hub; key phases are `calculateCallFrameInfo`, `calculateSaveRestoreBlocks`, `spillCalleeSavedRegs`, `calculateFrameObjectOffsets`, `insertPrologEpilogCode`, `replaceFrameIndices{,Backward}`. Notable helpers include `stashEntryDbgValues`, `assignCalleeSavedSpillSlots`, `updateLiveness`, stack-slot scavenging helpers, and `insertZeroCallUsedRegs`.
- Dependencies/integration: tightly coupled to `MachineFrameInfo`, `TargetFrameLowering`, `TargetInstrInfo`, `TargetRegisterInfo`, `RegScavenger`, shrink-wrapping save/restore points, WinEH data, debug metadata, and machine optimization remarks. It runs after RA and asserts `NoVRegs` when spilling CSRs.
- Risks/study notes: frame offset assignment mixes many target hooks and special cases (local allocation block, stack protector ordering, EH registration node, scavenging slot placement, reserved call frame, segmented stacks/HiPE); frame-index replacement must track `SPAdj` across call-frame pseudos and target-specific SP-changing instructions; zero-call-used-regs logic is subtle around return live-outs, terminator clobbers, and callee-saved exclusions.
