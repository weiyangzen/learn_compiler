# Research: sources/llvm-project/llvm/include/llvm/DebugInfo/PDB/Native/PDBFileBuilder.h

Source group: `group-006188-f96ba95e0760`
Grouped report: `Docs/researches/groups/group-006188-f96ba95e0760_research.md`

## `sources/llvm-project/llvm/include/llvm/DebugInfo/PDB/Native/PDBFileBuilder.h`
Writer-side builder for constructing a PDB/MSF container and its core streams. Important state includes builders for MSF/Info/DBI/GSI/TPI/IPI, a `PDBStringTableBuilder`, named-stream tracking, and injected-source staging via `InjectedSourceDescriptor`, `InjectedSourceTable`, and commit helpers. Dependencies include hash tables, named streams, memory buffers, and stream-builder classes; integration-wise this is the assembly point for emitting a new PDB. Risk/study note: injected-source bookkeeping mixes string-table ids, normalized names, and content streams, so serialization order matters.
