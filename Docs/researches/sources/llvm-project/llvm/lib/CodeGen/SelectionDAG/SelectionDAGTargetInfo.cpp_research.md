# Research: sources/llvm-project/llvm/lib/CodeGen/SelectionDAG/SelectionDAGTargetInfo.cpp

Source group: `group-006311-050de08dfb0e`
Grouped report: `Docs/researches/groups/group-006311-050de08dfb0e_research.md`

## `sources/llvm-project/llvm/lib/CodeGen/SelectionDAG/SelectionDAGTargetInfo.cpp`
- Purpose: provides default target-side SelectionDAG metadata behavior, specifically FP-exception classification for target opcodes.
- Important symbols/config:
  - destructors: `SelectionDAGTargetInfo::~SelectionDAGTargetInfo`, `SelectionDAGGenTargetInfo::~SelectionDAGGenTargetInfo`.
  - policy hook: `SelectionDAGTargetInfo::mayRaiseFPException`.
- Dependencies and integration:
  - Consumed by `SelectionDAGISel::mayRaiseFPException` when a node is a target opcode rather than a generic `ISD` opcode or machine opcode.
- Key behavior:
  - Default policy treats any target strict-FP opcode or target memory opcode as possibly raising FP exceptions.
- Risks:
  - Comment explicitly notes conservative overapproximation for all target memory opcodes; this can inhibit `NoFPExcept` propagation and affect optimization/exception semantics.
- Study notes:
  - Small file, but important for understanding why selected target nodes may keep FP-exception conservatism even when generic DAG nodes would not.
