# Research: sources/llvm-project/llvm/lib/DebugInfo/PDB/Native/DbiStream.cpp

Source group: `group-006327-ba2e6b2505b3`
Grouped report: `Docs/researches/groups/group-006327-ba2e6b2505b3_research.md`

## `sources/llvm-project/llvm/lib/DebugInfo/PDB/Native/DbiStream.cpp`
Purpose: reads and validates DBI stream 3, splits it into substreams, initializes module lists, section contributions/maps, section headers, and old/new FPO data. Important symbols: `reload`, `initializeSectionContributionData`, `initializeSectionHeadersData`, `initializeOldFpoRecords`, `initializeNewFpoRecords`, `createIndexedStreamForHeaderType`, and getters over header fields/substreams. Dependencies/integration: depends on `PDBFile`, `MappedBlockStream`, `DbiModuleList`, `DbgHeaderType`, COFF structures, `DebugFrameDataSubsectionRef`, and raw DBI constants. Risks/study notes: this file enforces strong structural invariants on DBI lengths/alignment and only supports certain section-contribution versions; it is the main native-reader entry point for DBI semantics.
