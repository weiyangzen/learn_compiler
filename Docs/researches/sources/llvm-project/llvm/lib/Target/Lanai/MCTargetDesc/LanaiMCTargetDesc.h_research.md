# Research: sources/llvm-project/llvm/lib/Target/Lanai/MCTargetDesc/LanaiMCTargetDesc.h

Source group: `group-006519-6f8d1569f2cc`
Grouped report: `Docs/researches/groups/group-006519-6f8d1569f2cc_research.md`

## `sources/llvm-project/llvm/lib/Target/Lanai/MCTargetDesc/LanaiMCTargetDesc.h`
Purpose: public MC target-desc declarations and generated enum exposure. Important symbols: factory functions for asm backend/code emitter/object writer plus generated register/instruction/subtarget enums. Dependencies/integration: included broadly across backend and MC code. Risks/study notes: this is the bridge between generated TableGen outputs and handwritten code.
