# Research: sources/llvm-project/llvm/lib/Target/DirectX/DXILResourceAccess.cpp

Source group: `group-006499-a092816906e2`
Grouped report: `Docs/researches/groups/group-006499-a092816906e2_research.md`

## `sources/llvm-project/llvm/lib/Target/DirectX/DXILResourceAccess.cpp`
- Purpose: lowers pointer-style resource accesses (`dx_resource_getpointer` plus GEP/load/store) into explicit DXIL resource load/store intrinsics, and legalizes merged handle/index control flow.
- Important symbols: `traverseGEPOffsets`, `createTypedBufferStore`, `emitRawStore`, `createRawStores`, `createTypedBufferLoad`, `createTextureLoad`, `emitRawLoad`, `createRawLoads`, `createCBufferLoad`, `collectUsedHandles`, `getAccessIndices`, `replaceHandleWithIndices`, `legalizeResourceHandles`, `replaceAccess`, and `transformResourcePointers`.
- Dependencies: uses `DXILResourceTypeAnalysis`, HLSL constants (`CBufferRowSizeInBytes`), IR dominance-aware control-flow reconstruction, and DirectX intrinsics.
- Integration role: bridge from pointer-semantics IR to explicit resource operations before `DXILOpLowering`; it also ensures pointer paths that merge multiple handles only survive when they still reference one logical binding.
- Risks: code assumes pointer uses are restricted to GEP/load/store and that resource pointers do not escape; unsupported resource kinds call fatal/unreachable paths, and cbuffer handling assumes specific row-alignment/layout rules.
- Study notes: the most subtle logic is index propagation through `phi`/`select` so one handle binding can survive divergent indexing; raw buffers fold byte offsets into the main index, while typed buffers/textures preserve element-space semantics.
