# Research: sources/llvm-project/llvm/include/llvm/Bitstream/BitstreamReader.h

Source group: `group-006167-d295c5456bf4`
Grouped report: `Docs/researches/groups/group-006167-d295c5456bf4_research.md`

## `sources/llvm-project/llvm/include/llvm/Bitstream/BitstreamReader.h`
- Purpose: low-level bitstream decoder used across LLVM binary formats, with cursors for raw bit reads and structured block/record traversal.
- Key symbols: `BitstreamBlockInfo`, `SimpleBitstreamCursor`, `BitstreamEntry`, `BitstreamCursor`, and methods for reading fixed/VBR fields, block entry/skip/end, abbrev parsing, record reading, and blockinfo loading.
- Integration/risk/study: heavy use of `Expected/Error` for malformed/truncated streams; alignment, word buffering, and code-size stack are core invariants; clients must manage block scopes correctly when using `AF_DontPopBlockAtEnd`.
