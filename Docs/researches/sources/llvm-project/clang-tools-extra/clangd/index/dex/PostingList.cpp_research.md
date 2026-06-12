# Research: sources/llvm-project/clang-tools-extra/clangd/index/dex/PostingList.cpp

## Purpose
This file implements compressed posting lists for Dex. A posting list stores sorted document IDs matching a search token and exposes them as an iterator leaf for query trees.

## Important APIs/Data Structures
`ChunkIterator` traverses `Chunk` arrays, decompressing one chunk at a time. `encodeVByte` and `readVByte` implement variable-byte delta encoding. `encodeStream` converts a sorted non-empty document sequence into fixed-size chunks. `Chunk::decompress`, `PostingList::PostingList`, and `PostingList::iterator` are the externally visible behavior from this implementation.

## Control Flow
Encoding stores the first document of each chunk as an uncompressed head, then writes positive deltas into the remaining payload until the next delta does not fit, at which point a new chunk starts. Decoding starts from the head and repeatedly reads VByte deltas until a zero terminator or payload exhaustion. `ChunkIterator::advanceTo` first binary-searches chunk heads, decompresses the candidate chunk, then uses `partition_point` inside the decompressed chunk.

## Dependencies
The file depends on `PostingList.h`, `Iterator.h`, `Token.h`, LLVM math helpers, and optional/assertion support.

## Integration Points
`IndexBuilder` in `Dex.cpp` materializes token posting lists with this class. `PostingList::iterator` becomes the leaf node consumed by `Iterator.cpp` composite iterators.

## Risks
The encoder asserts documents are non-empty and deltas are non-zero, so inputs must be sorted and duplicate-free. `readVByte` checks `Bytes.front()` before `Bytes.empty()`, which is safe only because callers pass non-empty fixed payloads; it would be fragile if reused more generally. Debug dumps decompress all chunks and can be expensive for dense tokens.

## Test/Build Signals
Tests should include round-trip compression, chunk-boundary behavior, `advanceTo` before/inside/after chunks, single-entry lists, dense and sparse IDs, and malformed payload assertions in debug builds.
