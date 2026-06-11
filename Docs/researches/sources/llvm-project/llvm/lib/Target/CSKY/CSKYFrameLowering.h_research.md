# Research: sources/llvm-project/llvm/lib/Target/CSKY/CSKYFrameLowering.h

Source group: `group-006496-27d85c86b6a4`
Grouped report: `Docs/researches/groups/group-006496-27d85c86b6a4_research.md`

## `sources/llvm-project/llvm/lib/Target/CSKY/CSKYFrameLowering.h`
- Purpose: declares the `TargetFrameLowering` subclass and its override surface for CSKY frame management.
- Important symbols/configuration: public hooks are `emitPrologue`, `emitEpilogue`, `getFrameIndexReference`, `determineCalleeSaves`, callee-save spill/restore helpers, `hasBP`, `hasReservedCallFrame`, and `eliminateCallFramePseudoInstr`; private helpers are `determineFrameLayout` and `adjustReg`.
- Integration, risks, study notes: `assignCalleeSavedSpillSlots` reverses `CSI` before default assignment, so spill ordering is intentionally customized; reading this header first gives the control points, then the `.cpp` explains the ABI- and subtarget-specific policy.
