# Research: sources/llvm-project/llvm/lib/Target/Lanai/LanaiRegisterInfo.cpp

Source group: `group-006519-6f8d1569f2cc`
Grouped report: `Docs/researches/groups/group-006519-6f8d1569f2cc_research.md`

## `sources/llvm-project/llvm/lib/Target/Lanai/LanaiRegisterInfo.cpp`
Purpose: target register semantics, reserved/callee-saved sets, base-pointer policy, and frame-index elimination. Important symbols: `getReservedRegs`, `requiresRegisterScavenging`, `eliminateFrameIndex`, `hasBasePointer`, `getRARegister`, `getFrameRegister`, `getBaseRegister`, `getCallPreservedMask`, plus helpers for opcode inversion and RM/SPLS to RRM conversion. Dependencies/integration: used during PEI and frame-index elimination; rewrites memory ops and arithmetic ops using `LanaiInstrInfo` and scavenger support. Risks/study notes: large or negative stack offsets trigger multi-instruction materialization and sometimes opcode replacement; correctness depends on exact operand layouts of affected instructions and on scavenger availability.
