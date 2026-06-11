# Research: sources/llvm-project/llvm/lib/Target/DirectX/DXILCBufferAccess.h

Source group: `group-006498-bfdf92774216`
Grouped report: `Docs/researches/groups/group-006498-bfdf92774216_research.md`

## `sources/llvm-project/llvm/lib/Target/DirectX/DXILCBufferAccess.h`
- Purpose: declaration of the new-pass-manager DXIL cbuffer access rewrite pass.
- Important symbols: `DXILCBufferAccess::run`.
- Integration role: pass pipeline hook for the transformation implemented in the `.cpp`.
- Risks/study notes: only the new PM type is declared here; legacy-pass factory is provided in the `.cpp` file.
