# Research: sources/llvm-project/llvm/lib/Bitstream/Reader/BitstreamReader.cpp

Source group: `group-006267-c8e06fb66885`
Grouped report: `Docs/researches/groups/group-006267-c8e06fb66885_research.md`

## `sources/llvm-project/llvm/lib/Bitstream/Reader/BitstreamReader.cpp`
- Purpose: implements `BitstreamCursor` block entry, abbreviation decoding, record skipping/reading, abbrev-definition parsing, and `BLOCKINFO_BLOCK` parsing.
- Important symbols: `EnterSubBlock()`, `skipRecord()`, `readRecord()`, `ReadAbbrevRecord()`, `ReadBlockInfoBlock()`, plus helper `readAbbreviatedField()`. Error paths use `Expected`/`Error` heavily and validate sizes/encodings.
- Dependencies/integration: depends on `llvm/Bitstream/BitstreamReader.h`, bitcode constants (`bitc::*`), `BitCodeAbbrev(Op)`, and the underlying `SimpleBitstreamCursor` read/jump APIs. `ReadBlockInfoBlock()` populates `BitstreamBlockInfo` with per-block abbrevs and optional names.
- Risks: malformed streams are handled defensively, but size plausibility and boundary checks are critical because array/blob records can jump large distances. The code assumes abbrev array/blob placement rules and treats violations as illegal byte sequences.
- Study notes: compare `skipRecord()` and `readRecord()` together; they implement nearly parallel decode logic, one discarding payload and one materializing it. Blob handling is optimized to hand out `StringRef` without copying when possible.
