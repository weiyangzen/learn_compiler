# Research: sources/llvm-project/llvm/lib/Target/ARM/ARMBranchTargets.cpp

Source group: `group-006473-e853bb9e66f0`
Grouped report: `Docs/researches/groups/group-006473-e853bb9e66f0_research.md`

## `sources/llvm-project/llvm/lib/Target/ARM/ARMBranchTargets.cpp`
- Purpose: hardening pass that inserts Thumb BTI/PACBTI landing instructions for indirect control-flow protection on ARM v8.1-M style branch target enforcement.
- Important symbols: `ARMBranchTargets` pass with `runOnMachineFunction()` and helper `addBTI()`. It inserts `ARM::t2BTI` by default, or upgrades a leading `ARM::t2PAC` in the entry block into `ARM::t2PACBTI`.
- Dependencies/config: gated by `ARMFunctionInfo::branchTargetEnforcement()`. Uses `ARMInstrInfo`, `MachineInstrBuilder`, and basic-block properties such as `isMachineBlockAddressTaken`, `isIRBlockAddressTaken`, and `isEHPad`.
- Integration role: runs as a CFG-preserving machine pass that annotates function entry and address-taken/landing-pad blocks so indirect calls/branches trap on invalid targets when hardware enforcement is active.
- Risks/study notes: insertion point intentionally skips meta instructions, including EH labels, so debug/unwind placement matters. The pass explicitly excludes jump-table destinations in ARM/Thumb1 PACBTI-unsupported modes; that boundary is an important design constraint.
