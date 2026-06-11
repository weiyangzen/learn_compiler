# Research: sources/llvm-project/llvm/include/llvm/Bitcode/BitcodeAnalyzer.h

Source group: `group-006167-d295c5456bf4`
Grouped report: `Docs/researches/groups/group-006167-d295c5456bf4_research.md`

## `sources/llvm-project/llvm/include/llvm/Bitcode/BitcodeAnalyzer.h`
- Purpose: declares a bitcode statistics/dump tool API that walks a bitstream and records per-block/per-record frequency and size metrics.
- Key symbols: `CurStreamTypeType`, `BCDumpOptions`, `BitcodeAnalyzer`, nested `PerRecordStats` and `PerBlockIDStats`, plus methods `analyze`, `printStats`, `parseBlock`, `decodeMetadataStringsBlob`.
- Integration/risk/study: depends on low-level `BitstreamReader`; optional `BlockInfoBuffer` and hash checking support imply dual-stream analysis; stateful counters mean one analyzer instance is tied to one traversal.
