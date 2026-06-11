# Research: sources/llvm-project/llvm/lib/Target/DirectX/DXILForwardHandleAccesses.h

Source group: `group-006498-bfdf92774216`
Grouped report: `Docs/researches/groups/group-006498-bfdf92774216_research.md`

## `sources/llvm-project/llvm/lib/Target/DirectX/DXILForwardHandleAccesses.h`
- Purpose: declaration of the function pass that forwards handle accesses.
- Important symbols: `DXILForwardHandleAccesses::run`.
- Integration role: new-pass-manager API corresponding to the cleanup pass in the `.cpp`.
- Risks/study notes: filename guard omits the final `ES` in `ACCESS`, but is internally consistent.
