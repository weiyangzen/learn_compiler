# Research: sources/llvm-project/llvm/lib/Target/DirectX/CBufferDataLayout.cpp

Source group: `group-006498-bfdf92774216`
Grouped report: `Docs/researches/groups/group-006498-bfdf92774216_research.md`

## `sources/llvm-project/llvm/lib/Target/DirectX/CBufferDataLayout.cpp`
- Purpose: computes constant-buffer allocation sizes, including legacy HLSL packing rules.
- Important symbols: private `LegacyCBufferLayout`, nested `LegacyStructLayout`, `applyRowAlign`, `getTypeAllocSize`, `getStructLayout`, and public `CBufferDataLayout::getTypeAllocSizeInBytes`.
- Layout rules: legacy mode uses 16-byte row alignment, store size instead of ABI alignment for scalars, row-aligned array elements, and cached per-`StructType` layouts with element offsets.
- Dependencies: relies on `DataLayout`, LLVM IR type classes, and `TypeSize`.
- Integration role: utility for DXIL/HLSL lowering where cbuffer layout must match DirectX packing semantics rather than generic LLVM layout.
- Risks/study notes: arrays with zero elements and scalable sizes are handled only as visible here; `getElementLegacyOffset` exists but is not used in this file, suggesting consumers elsewhere or future use.
