# Research: sources/llvm-project/llvm/lib/Target/AVR/AVRSelectionDAGInfo.h

Source group: `group-006492-acac7542bbea`
Grouped report: `Docs/researches/groups/group-006492-acac7542bbea_research.md`

## `sources/llvm-project/llvm/lib/Target/AVR/AVRSelectionDAGInfo.h`
- Purpose: declaration for AVR’s `SelectionDAGTargetInfo` subclass.
- Important symbols: includes generated SDNode enums via `GET_SDNODE_ENUM`, exposing AVR-specific DAG node IDs used by lowering/patterns.
- Integration role: type hook used by `AVRSubtarget` to publish DAG info to the rest of LLVM.
- Dependencies: `SelectionDAGTargetInfo.h`, generated `AVRGenSDNodeInfo.inc`.
- Study notes: useful mainly to locate the generated enum namespace backing `AVRISD::*`.
