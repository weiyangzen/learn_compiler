# Research: sources/llvm-project/llvm/include/llvm/DebugInfo/PDB/Native/DbiStreamBuilder.h

Source group: `group-006187-d99184cdcf84`
Grouped report: `Docs/researches/groups/group-006187-d99184cdcf84_research.md`

## `sources/llvm-project/llvm/include/llvm/DebugInfo/PDB/Native/DbiStreamBuilder.h`
Purpose: builds the DBI stream and related per-module/debug substreams for PDB writing. Important symbols: setters for DBI header fields, debug-stream insertion, EC-name table, globals/publics/symbol record stream indices, new/old FPO accumulation, module/source-file registration, section contribution/map construction, `finalizeMsfLayout`, and `commit`. Dependencies/integration: coordinates `MSFBuilder`, `DbiModuleDescriptorBuilder`, `PDBStringTableBuilder`, and raw DBI record types. Risks/study notes: commit/finalize must synchronize many substream sizes and indices; file-info and names-buffer generation are explicit internal phases that can easily drift if offsets are miscomputed.
