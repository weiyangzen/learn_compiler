# Research: sources/llvm-project/llvm/lib/DebugInfo/PDB/Native/DbiModuleDescriptorBuilder.cpp

Source group: `group-006327-ba2e6b2505b3`
Grouped report: `Docs/researches/groups/group-006327-ba2e6b2505b3_research.md`

## `sources/llvm-project/llvm/lib/DebugInfo/PDB/Native/DbiModuleDescriptorBuilder.cpp`
Purpose: builds one MODI record and its associated module symbol stream for PDB emission. Important symbols: symbol accumulation APIs, C13 subsection accumulation, `finalize`, `finalizeMsfLayout`, `commit`, and `commitSymbolStream`; `calculateDiSymbolStreamSize` defines emitted symbol-stream framing. Dependencies/integration: uses `MSFBuilder`, `WritableMappedBlockStream`, CodeView symbol/debug-subsection builders, and string-table fixups. Risks/study notes: relies on 4-byte PDB symbol alignment and a caller-supplied merge callback for unmerged symbols; global-refs substream is explicitly stubbed as zero, so feature completeness is intentionally partial.
