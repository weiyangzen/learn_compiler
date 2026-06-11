# Research: sources/llvm-project/llvm/lib/Target/Lanai/MCTargetDesc/LanaiBaseInfo.h

Source group: `group-006519-6f8d1569f2cc`
Grouped report: `Docs/researches/groups/group-006519-6f8d1569f2cc_research.md`

## `sources/llvm-project/llvm/lib/Target/Lanai/MCTargetDesc/LanaiBaseInfo.h`
Purpose: shared MC/backend constants and helper mapping. Important symbols: `LanaiII::TOF` operand flags (`MO_NO_FLAG`, `MO_ABS_HI`, `MO_ABS_LO`) and `getLanaiRegisterNumbering`. Dependencies/integration: used by lowering, code emitter, and MC layers to map abstract operands to encoded forms. Risks/study notes: register numbering helper duplicates alias handling explicitly; any register-table changes must stay consistent here.
