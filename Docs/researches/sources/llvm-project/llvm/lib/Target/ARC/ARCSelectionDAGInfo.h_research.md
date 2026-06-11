# Research: sources/llvm-project/llvm/lib/Target/ARC/ARCSelectionDAGInfo.h

Source group: `group-006470-3b2ee163aaee`
Grouped report: `Docs/researches/groups/group-006470-3b2ee163aaee_research.md`

## `sources/llvm-project/llvm/lib/Target/ARC/ARCSelectionDAGInfo.h`
Declares the lightweight ARC `SelectionDAGTargetInfo` subclass and imports generated SD-node enums.

Integration role:
- Gives the subtarget a concrete `SelectionDAGTargetInfo` object.
- Required for generated ARC SD-node descriptions to exist at compile time.

Study note:
- Header is pure scaffolding.
