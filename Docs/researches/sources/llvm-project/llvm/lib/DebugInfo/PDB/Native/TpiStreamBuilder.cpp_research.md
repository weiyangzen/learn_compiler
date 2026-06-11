# Research: sources/llvm-project/llvm/lib/DebugInfo/PDB/Native/TpiStreamBuilder.cpp

Source group: `group-006328-9762a491f803`
Grouped report: `Docs/researches/groups/group-006328-9762a491f803_research.md`

## `sources/llvm-project/llvm/lib/DebugInfo/PDB/Native/TpiStreamBuilder.cpp`
- Writer for TPI/IPI streams: accumulates aligned type-record buffers and hashes, tracks `TypeIndexOffsets` at 8 KiB boundaries, finalizes the stream header, and emits a separate hash stream when hashes exist.
- Important state is `TypeRecordCount`, `TypeRecordBytes`, `TypeHashes`, `TypeIndexOffsets`, `HashStreamIndex`, and `Header`. `finalizeMsfLayout()` allocates both the main stream and hash stream; `commit()` writes header, records, hashes, then index offsets.
- Integration is with `PDBFileBuilder`. Risks: alignment is enforced by assertions, hash buckets are stored modulo `MaxTpiHashBuckets - 1`, and no hash-adjuster data is written.
