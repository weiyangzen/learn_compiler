# Research: sources/llvm-project/llvm/lib/Target/AArch64/AArch64CondBrTuning.cpp

Source group: `group-006399-49380b6a6859`
Grouped report: `Docs/researches/groups/group-006399-49380b6a6859_research.md`

## `sources/llvm-project/llvm/lib/Target/AArch64/AArch64CondBrTuning.cpp`

Purpose: transforms `CBZ/CBNZ/TBZ/TBNZ` into `B.cond` when an already-computed arithmetic/logic result can set NZCV “for free”.

Important symbols/configuration:
- `getOperandDef` requires the tested value to come from a uniquely-defined virtual register.
- `convertToFlagSetting` rewrites defining ops to their flag-setting opcode or revives existing NZCV defs.
- `convertToCondBr` maps zero/sign-bit tests to `EQ/NE/PL/MI`.
- `tryToTuneBranch` recognizes eligible 32-bit and 64-bit add/sub/and/bic families, including already flag-setting forms.

Dependencies/integration:
- Uses `AArch64InstrInfo::convertToFlagSettingOpc`, `getBranchDestBlock`, and `isNZCVTouchedInInstructionRange`.
- Preserves CFG; only local instruction substitution within a block.
- Depends on `MachineRegisterInfo` one-use checks to decide whether the original arithmetic destination can become `WZR/XZR`.

Risks:
- Limited to branches whose input comes from a single vreg-def in the same block; copy chains and more complex producers are ignored.
- For `TBZ/TBNZ`, only sign-bit tests (`31` or `63`) are convertible.
- Pass stops after one successful branch rewrite per block to avoid multiple NZCV consumers/clobbers.

Study notes:
- If the producer is already `ADDS/SUBS/ANDS/BICS`, the pass keeps it and only clears deadness on implicit NZCV.
- The branch opcode conversion is purely semantic mapping; the value-producing instruction still determines whether flags mean zero or sign.
