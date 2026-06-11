# Research: sources/llvm-project/llvm/lib/Target/ARC/ARCBranchFinalize.cpp

Source group: `group-006469-d58d1360b7e2`
Grouped report: `Docs/researches/groups/group-006469-d58d1360b7e2_research.md`

## `sources/llvm-project/llvm/lib/Target/ARC/ARCBranchFinalize.cpp`
- Purpose: Late ARC machine pass that replaces pseudo conditional branches with either direct `BRcc_*` forms or explicit `CMP` + `Bcc` sequences.
- Important symbols:
  - `ARCBranchFinalize : MachineFunctionPass`
  - `getCCForBRcc`: maps full ARC condition codes to the restricted 3-bit `BRcc` encoding (`EQ/NE/LT/GE/LO/HS` only).
  - `isBRccPseudo`, `getBRccForPseudo`, `getCmpForPseudo`: pseudo classification helpers.
  - `replaceWithBRcc`, `replaceWithCmpBcc`: actual rewriting routines.
  - `runOnMachineFunction`: estimates total function size and rewrites pseudo branches.
- Dependencies and integration:
  - Uses `ARCInstrInfo`, `ARCInfo` condition-code constants, `MachineInstrBuilder`, `TargetInstrInfo`, and LLVM pass initialization.
  - Intended as a post-isel branch legalization/finalization step.
- Study notes:
  - The rewrite chooses `BRcc` only when the whole estimated function size fits `isInt<9>(MaxSize)` and the condition code is one of the six supported branch conditions.
  - Otherwise it falls back to `CMP_rr/CMP_ru6` followed by `Bcc`.
- Risks:
  - `Changed` is initialized `false` and never set `true`, so the pass reports no changes even when it rewrites instructions.
  - `BlockToPCMap` and recorded per-branch PCs are unused in the final decision; range is based on whole-function `MaxSize`, not actual branch distance.
  - `MachineDominatorTreeWrapperPass` is declared as a dependency but not used in visible code.
