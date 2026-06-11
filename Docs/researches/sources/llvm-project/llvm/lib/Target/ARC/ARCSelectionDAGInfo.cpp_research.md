# Research: sources/llvm-project/llvm/lib/Target/ARC/ARCSelectionDAGInfo.cpp

Source group: `group-006470-3b2ee163aaee`
Grouped report: `Docs/researches/groups/group-006470-3b2ee163aaee_research.md`

## `sources/llvm-project/llvm/lib/Target/ARC/ARCSelectionDAGInfo.cpp`
Constructs the ARC `SelectionDAGGenTargetInfo` wrapper using generated SD-node descriptions. Implementation is minimal: constructor wires in `ARCGenSDNodeInfo`, destructor is defaulted.

Integration:
- Exposes ARC-specific SD-node metadata to generic DAG infrastructure.
- Owned by `ARCSubtarget`.

Study note:
- Real ARC lowering logic is elsewhere; this file is generated-info plumbing.
