# Research: sources/llvm-project/clang/lib/CodeGen/HLSLBufferLayoutBuilder.cpp

Source group: `group-004890-2e51079731e8`
Grouped report: `Docs/researches/groups/group-004890-2e51079731e8_research.md`

## `sources/llvm-project/clang/lib/CodeGen/HLSLBufferLayoutBuilder.cpp`
- Purpose: implements HLSL constant-buffer layout synthesis as LLVM types, including row-based padding rules shared by DirectX and SPIR/SPIR-V backends.
- Important symbols:
  - `CBufferRowSize` is the 16-byte row quantum sourced from `llvm::hlsl::CBufferRowSizeInBytes`.
  - `layOutStruct` walks base classes plus fields, optionally sorts by explicit `CGHLSLOffsetInfo`, inserts target-specific padding types, and caches the resulting packed `llvm::StructType`.
  - `padArrayElements` encodes the HLSL rule “pad every element except the last to row alignment” by building either an array or a struct-of-array-plus-tail.
  - `layOutArray`, `layOutMatrix`, `layOutType` dispatch on Clang type categories and reuse `ConvertTypeForMem` for element representation.
- Dependencies/configuration:
  - Depends on `CGHLSLRuntime` for caching layout types, `CodeGenModule` for data layout / LLVM context / type conversion, and target hooks for padding-type creation.
  - Explicit offsets come from `CGHLSLOffsetInfo`; unspecified offsets are laid out by builder rules.
- Integration role:
  - Produces ABI-relevant LLVM memory types for HLSL buffers, not just semantic AST layout.
  - Matrix handling assumes `ConvertTypeForMem` already encoded row/column-major and bool-promotion rules, so this layer focuses on cbuffer row padding.
- Risks:
  - The cache lookup explicitly has a `TODO` about whether `OffsetInfo` should be part of the cache key; visible code caches only by `RecordType`.
  - Multiple inheritance is rejected by assertion.
  - Size/alignment calculations convert bits to bytes manually and assume target hooks can always synthesize padding types.
- Study notes:
  - The layout algorithm is easiest to follow as `CurrentOffset -> compute Size/Align -> optionally row-align -> honor explicit offset -> insert padding -> append field`.
  - Array padding shape is nontrivial: for padded arrays, the emitted LLVM type is not a plain `[N x T]`.
