# Research: sources/llvm-project/llvm/lib/Support/BinaryStreamReader.cpp

Source group: `group-006385-95b9accc4521`
Grouped report: `Docs/researches/groups/group-006385-95b9accc4521_research.md`

## `sources/llvm-project/llvm/lib/Support/BinaryStreamReader.cpp`
- Purpose: sequential cursor-based reader over `BinaryStreamRef` / `BinaryStream`.
- Important symbols/config: constructors from ref, stream, byte array, or string; cursor-advancing methods `readBytes`, `readLongestContiguousChunk`, `readULEB128`, `readSLEB128`, `readCString`, `readWideString`, `readFixedString`, `readStreamRef`, `readSubstream`, `skip`, `padToAlignment`, `peek`, `split`.
- Dependencies: `BinaryStreamRef`, `BinaryStreamError`, `LEB128` helpers.
- Integration role: convenience layer on top of random-access streams for parsers that consume bytes in order.
- Risks: `peek()` asserts on failure and is not error-returning; `readCString` and `readWideString` can walk chunk-by-chunk until terminator, so malformed unterminated input surfaces as read errors only when the stream ends.
- Study notes: `readCString` scans using `readLongestContiguousChunk`, then rewinds to extract the exact slice; `split` creates two independent readers from the current offset.
