# Research: sources/llvm-project/llvm/lib/Target/Lanai/LanaiSelectionDAGInfo.h

Source group: `group-006519-6f8d1569f2cc`
Grouped report: `Docs/researches/groups/group-006519-6f8d1569f2cc_research.md`

## `sources/llvm-project/llvm/lib/Target/Lanai/LanaiSelectionDAGInfo.h`
Purpose: declaration of Lanai `SelectionDAGTargetInfo`. Important symbols: SDNode enum include and `EmitTargetCodeForMemcpy` override. Dependencies/integration: paired with generated SDNode descriptions from TableGen. Risks/study notes: small interface; useful mainly because Lanai defines custom ISD nodes elsewhere.
