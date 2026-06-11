# Research: sources/llvm-project/llvm/lib/Object/Binary.cpp

Source group: `group-006366-30fd8b5bf9fc`
Grouped report: `Docs/researches/groups/group-006366-30fd8b5bf9fc_research.md`

## `sources/llvm-project/llvm/lib/Object/Binary.cpp`
- Purpose: factory for creating the right `object::Binary` subclass from magic bytes or a path.
- Important symbols: `createBinary(MemoryBufferRef, ...)` magic switch dispatching to `Archive`, `ObjectFile::createSymbolicFile`, `MachOUniversalBinary`, `WindowsResource`, `OffloadBinary`, `MinidumpFile`, and `TapiUniversal`; overload that opens a file and returns `OwningBinary`.
- Dependencies/integration: foundational entry point for object-layer consumers, including objcopy dispatch and archive member materialization.
- Risks/study notes: unsupported or ambiguous magic returns `invalid_file_type`; offload bundles and PDBs are intentionally excluded from the generic `Binary` path in this visible implementation.
