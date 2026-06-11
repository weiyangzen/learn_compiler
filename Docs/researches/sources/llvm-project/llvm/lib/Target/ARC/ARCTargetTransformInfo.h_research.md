# Research: sources/llvm-project/llvm/lib/Target/ARC/ARCTargetTransformInfo.h

Source group: `group-006470-3b2ee163aaee`
Grouped report: `Docs/researches/groups/group-006470-3b2ee163aaee_research.md`

## `sources/llvm-project/llvm/lib/Target/ARC/ARCTargetTransformInfo.h`
Defines a thin ARC-specific `BasicTTIImplBase` wrapper. It mostly just stores `ARCSubtarget` and `ARCTargetLowering` pointers and relies on inherited default behavior.

Integration:
- Returned by `ARCTargetMachine::getTargetTransformInfo`.
- Exists so ARC can later override TTI queries without changing callers.

Study note:
- No custom cost/model overrides appear in this subset.
