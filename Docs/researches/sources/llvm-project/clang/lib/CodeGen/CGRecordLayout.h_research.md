# Research: sources/llvm-project/clang/lib/CodeGen/CGRecordLayout.h

Source group: `group-004885-e7a8fc7aea15`
Grouped report: `Docs/researches/groups/group-004885-e7a8fc7aea15_research.md`

## `sources/llvm-project/clang/lib/CodeGen/CGRecordLayout.h`
- Purpose: public CodeGen-side representation of lowered record layout, including LLVM struct types, field-to-index mappings, base-subobject mappings, and bitfield access metadata.
- Important symbols:
  - `CGBitFieldInfo`: describes how to access one AST bitfield from lowered storage. Core fields are `Offset`, `Size`, `IsSigned`, `StorageSize`, `StorageOffset`, plus AAPCS-specific volatile alternatives `VolatileOffset`, `VolatileStorageSize`, `VolatileStorageOffset`.
  - `CGBitFieldInfo::MakeInfo(...)`: static helper still used externally per comment.
  - `CGRecordLayout`: owns `CompleteObjectType`, `BaseSubobjectType`, `FieldInfo`, `BitFields`, `NonVirtualBases`, `CompleteObjectVirtualBases`, and zero-initializability flags.
  - Query APIs: `getLLVMFieldNo`, `getBitFieldInfo`, `getNonVirtualBaseLLVMFieldNo`, `getVirtualBaseIndex`, `isZeroInitializable`, `isZeroInitializableAsBase`.
- Dependencies/configuration:
  - Uses AST types such as `FieldDecl`, `CXXRecordDecl`, `CharUnits`.
  - Uses LLVM `StructType` and `DenseMap`.
  - Canonical declaration normalization is built into field lookup APIs.
- Integration role: this is the central handoff object from record-layout lowering to the rest of CodeGen. Other emission paths can ask “which LLVM field contains this source field/base/bitfield?” without recomputing layout logic.
- Risks:
  - `getLLVMFieldNo` is documented for non-bitfields; bitfields are stored separately and require `getBitFieldInfo`, so callers must choose the right API.
  - `getBitFieldInfo` asserts that the decl is a bitfield and present in the map; missing population in the builder is a hard failure.
  - Zero-initializability is split between complete-object and base-subobject views, so consumers must select the correct flavor.
- Study notes:
  - Pair this header with `CGRecordLayoutBuilder.cpp`; the header is mostly storage/query surface, while the builder defines the ABI-sensitive rules.
  - The volatile bitfield fields are specifically for AAPCS behavior, not generic bitfield lowering.
