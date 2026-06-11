# Research: sources/llvm-project/llvm/lib/Target/AVR/AVRSelectionDAGInfo.cpp

Source group: `group-006492-acac7542bbea`
Grouped report: `Docs/researches/groups/group-006492-acac7542bbea_research.md`

## `sources/llvm-project/llvm/lib/Target/AVR/AVRSelectionDAGInfo.cpp`
- Purpose: constructs AVR’s generated SelectionDAG node info table wrapper.
- Important symbols: `AVRSelectionDAGInfo::AVRSelectionDAGInfo()` passes `AVRGenSDNodeInfo` into `SelectionDAGGenTargetInfo`; destructor is defaulted.
- Integration role: lightweight glue letting generated AVR SDNode metadata participate in SelectionDAG infrastructure.
- Dependencies: generated `AVRGenSDNodeInfo.inc`.
- Study notes: no target-specific policy here; it exists so custom SDNodes declared in `.td` files have runtime metadata.
