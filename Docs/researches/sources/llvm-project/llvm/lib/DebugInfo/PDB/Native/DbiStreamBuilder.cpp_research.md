# Research: sources/llvm-project/llvm/lib/DebugInfo/PDB/Native/DbiStreamBuilder.cpp

Source group: `group-006327-ba2e6b2505b3`
Grouped report: `Docs/researches/groups/group-006327-ba2e6b2505b3_research.md`

## `sources/llvm-project/llvm/lib/DebugInfo/PDB/Native/DbiStreamBuilder.cpp`
Purpose: constructs and serializes a DBI stream, including header, MODI records, file-info, section contributions/map, EC names, and optional debug substreams. Important symbols: setters for DBI header fields, `addModuleInfo`, `addModuleSourceFile`, `generateFileInfoSubstream`, `finalize`, `finalizeMsfLayout`, `createSectionMap`, and `commit`. Dependencies/integration: uses `MSFBuilder`, `DbiModuleDescriptorBuilder`, COFF section flags, `WritableMappedBlockStream`, `ECNamesBuilder`, and parallel symbol-stream commits. Risks/study notes: file-info serialization is layout-sensitive and stores source-file offsets by writing the names buffer first; section map generation is based on inferred reverse-engineered behavior, explicitly noting unknown fields.
