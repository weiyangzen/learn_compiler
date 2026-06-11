# Research: sources/llvm-project/llvm/lib/Target/Hexagon/HexagonSelectionDAGInfo.h

Source group: `group-006515-fb5bf98003ef`
Grouped report: `Docs/researches/groups/group-006515-fb5bf98003ef_research.md`

## `sources/llvm-project/llvm/lib/Target/Hexagon/HexagonSelectionDAGInfo.h`
Purpose: declares Hexagon-specific SelectionDAG nodes and the `HexagonSelectionDAGInfo` interface. Important symbols are `HexagonISD::NodeType` entries such as `CALLR`, predicate/vector conversion ops (`D2P`, `P2D`, `V2Q`, `Q2V`), legalization wrappers `TL_EXTEND`/`TL_TRUNCATE`, and markers `TYPECAST`/`ISEL`.

Dependencies/integration: extends `SelectionDAGGenTargetInfo` and generated SDNode enums from `HexagonGenSDNodeInfo.inc`. Study note: comments around `TL_EXTEND`/`TL_TRUNCATE` are important because they explain a non-obvious legalization strategy: intentionally blocking DAG folding so type legalization can proceed in single-step form.
