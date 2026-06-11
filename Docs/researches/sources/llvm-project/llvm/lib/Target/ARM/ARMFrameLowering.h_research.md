# Research: sources/llvm-project/llvm/lib/Target/ARM/ARMFrameLowering.h

Source group: `group-006476-809e6f2f746f`
Grouped report: `Docs/researches/groups/group-006476-809e6f2f746f_research.md`

## `sources/llvm-project/llvm/lib/Target/ARM/ARMFrameLowering.h`
Purpose: declares the ARM-specific `TargetFrameLowering` subclass and its override surface. It is the public contract for the implementation in `ARMFrameLowering.cpp`.

Important symbols/configuration:
- `ARMFrameLowering : public TargetFrameLowering` with stored `const ARMSubtarget &STI`.
- Core overrides: `emitPrologue`, `emitEpilogue`, `spillCalleeSavedRegisters`, `restoreCalleeSavedRegisters`, `determineCalleeSaves`, `adjustForSegmentedStacks`, `enableShrinkWrapping`, `assignCalleeSavedSpillSlots`, `getCalleeSavedSpillSlots`, `eliminateCallFramePseudoInstr`.
- ARM-specific helpers exposed on the class: `keepFramePointer`, `isFPReserved`, `requiresAAPCSFrameRecord`, `ResolveFrameIndexReference`, `updateLRRestored`.
- `isProfitableForNoCSROpt` is hardcoded false, documenting an ARM code-size tradeoff: PUSH/POP can save many registers cheaply, so generic “no CSR” optimization is not desirable.

Dependencies:
- Depends on LLVM frame lowering interfaces plus forward declarations for ARM subtarget, machine function, and callee-save info.
- Private helper declarations mirror the implementation split for grouped push/pop and FP status save/restore emission.

Integration role:
- Establishes which frame-lowering decisions are ARM-target overrides versus inherited generic behavior.
- Signals that ARM owns both low-level emission and higher-level policy such as shrink wrapping support, spill slot assignment, and split-stack adjustment.

Risks:
- The header is thin, so behavioral coupling is mostly implicit; callers must know many helper methods have target-specific invariants not visible here.
- `ResolveFrameIndexReference` is ARM-specific API beyond the generic override surface, so backend-local users may depend on details that are easy to break during refactors.

Study notes:
- Use this file as an index for the implementation: overrides correspond closely to PEI/frame-lowering extension points.
- The private helper names reveal the main decomposition: grouped CSR pushes/pops and FP status register handling are treated specially from ordinary GPR/DPR saves.
