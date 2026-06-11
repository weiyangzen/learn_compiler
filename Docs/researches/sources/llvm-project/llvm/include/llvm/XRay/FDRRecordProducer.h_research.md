# Research: sources/llvm-project/llvm/include/llvm/XRay/FDRRecordProducer.h

Source group: `group-006248-10661c8c3b9e`
Grouped report: `Docs/researches/groups/group-006248-10661c8c3b9e_research.md`

## `sources/llvm-project/llvm/include/llvm/XRay/FDRRecordProducer.h`
- Purpose: producer-side abstractions for yielding FDR records, with a file-backed implementation.
- Important symbols: abstract `RecordProducer`, `FileBasedRecordProducer`, `findNextBufferExtent`, `produce`.
- Dependencies/config: relies on `XRayFileHeader`, `DataExtractor`, mutable offset pointer, and current-buffer byte tracking.
- Integration role: source side of XRay FDR decoding pipelines.
- Risks: producer API promises either `Error` or non-null record; buffer-byte and offset tracking must stay consistent across partial reads. File parsing depends on log version/header semantics outside this header.
- Study notes: the file-backed producer speculatively searches for `BufferExtents` records to resynchronize with log structure.
