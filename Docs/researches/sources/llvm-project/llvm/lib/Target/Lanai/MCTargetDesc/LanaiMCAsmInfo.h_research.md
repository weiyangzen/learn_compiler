# Research: sources/llvm-project/llvm/lib/Target/Lanai/MCTargetDesc/LanaiMCAsmInfo.h

Source group: `group-006519-6f8d1569f2cc`
Grouped report: `Docs/researches/groups/group-006519-6f8d1569f2cc_research.md`

## `sources/llvm-project/llvm/lib/Target/Lanai/MCTargetDesc/LanaiMCAsmInfo.h`
Purpose: declaration of Lanai asm-info class and Lanai MC specifier enum. Important symbols: `LanaiMCAsmInfo`, override for `printSpecifierExpr`, and `Lanai::{S_None,S_ABS_HI,S_ABS_LO}`. Dependencies/integration: shared between asm info, MC lowering, and code emitter. Risks/study notes: specifier enum is effectively part of Lanai relocation syntax ABI.
