# Research: sources/llvm-project/llvm/lib/Target/DirectX/DXILCBufferAccess.cpp

Source group: `group-006498-bfdf92774216`
Grouped report: `Docs/researches/groups/group-006498-bfdf92774216_research.md`

## `sources/llvm-project/llvm/lib/Target/DirectX/DXILCBufferAccess.cpp`
- Purpose: rewrites cbuffer member globals into `dx_resource_getpointer` accesses through the resource handle global.
- Important symbols: `replaceUsersOfGlobal`, `replaceCBufferAccesses`, new-pass `DXILCBufferAccess`, legacy `DXILCBufferAccessLegacy`.
- Dependencies: HLSL cbuffer metadata (`hlsl::CBufferMetadata`), DirectX resource intrinsics, and `convertUsersOfConstantsToInstructions`.
- Integration role: removes frontend-style per-member globals and replaces them with pointer-producing intrinsics plus explicit handle loads, then erases the metadata.
- Behavior details: each use of a member global becomes `load handle` + `dx_resource_getpointer(handle, offset)`, then the original member global is deleted.
- Risks/study notes: code asserts all uses are instruction uses; comments explicitly note constants/metadata are not handled. Offset typing and pointer type preservation depend on the intrinsic’s declared return type.
