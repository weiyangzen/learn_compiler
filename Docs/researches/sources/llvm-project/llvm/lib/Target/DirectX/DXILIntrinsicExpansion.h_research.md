# Research: sources/llvm-project/llvm/lib/Target/DirectX/DXILIntrinsicExpansion.h

Source group: `group-006498-bfdf92774216`
Grouped report: `Docs/researches/groups/group-006498-bfdf92774216_research.md`

## `sources/llvm-project/llvm/lib/Target/DirectX/DXILIntrinsicExpansion.h`
- Purpose: declaration of the intrinsic-expansion pass.
- Important symbols: `DXILIntrinsicExpansion::run`.
- Integration role: new-pass-manager hook for the large legalization pass in the `.cpp`.
- Risks/study notes: scope in header says “intrinsics that don't have DXIL opCodes”; implementation also handles some version-conditional cases for ops that conceptually exist but need fallback lowering.
