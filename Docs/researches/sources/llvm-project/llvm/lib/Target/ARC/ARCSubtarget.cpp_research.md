# Research: sources/llvm-project/llvm/lib/Target/ARC/ARCSubtarget.cpp

Source group: `group-006470-3b2ee163aaee`
Grouped report: `Docs/researches/groups/group-006470-3b2ee163aaee_research.md`

## `sources/llvm-project/llvm/lib/Target/ARC/ARCSubtarget.cpp`
Constructs ARC subtarget state: generated subtarget info base, `ARCInstrInfo`, `ARCFrameLowering`, `ARCTargetLowering`, and `ARCSelectionDAGInfo`.

Important behavior:
- Constructor initializes all target backend components and allocates `TSInfo`.
- `getSelectionDAGInfo` exposes the owned DAG info object.

Integration:
- Central dependency hub for the ARC backend; nearly every ARC component is reached through `MachineFunction::getSubtarget<ARCSubtarget>()`.

Study note:
- Feature parsing hook `ParseSubtargetFeatures` is declared in the header and generated externally; this file does not explicitly invoke it.
