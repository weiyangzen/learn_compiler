# Research: sources/llvm-project/clang-tools-extra/clangd/index/dex/PostingList.h

## Purpose
This header declares Dex's compressed posting-list storage. Posting lists map index tokens to sorted sets of symbol document IDs and act as query-tree leaves.

## Important APIs/Data Structures
`Chunk` is a 32-byte fixed-size storage unit with a raw `Head` `DocID` and VByte-encoded `Payload`. `Chunk::PayloadSize` is sized to keep `sizeof(Chunk) == 32`, enforced by static assert. `PostingList` owns a `const std::vector<Chunk>`, constructs from `ArrayRef<DocID>`, exposes `iterator(const Token*)`, and reports external storage with `bytes()`.

## Control Flow
Callers pass a sorted document array to `PostingList`. The implementation compresses it into chunks and later creates iterators that decompress chunks lazily as query execution advances.

## Dependencies
The header depends on `Iterator.h`, LLVM `ArrayRef`/`SmallVector`, standard arrays/vectors, and forward-declares `Token` for optional diagnostic naming.

## Integration Points
`Dex::InvertedIndex` stores `Token -> PostingList`. The optional `Token*` passed to `iterator` is used for human-readable query-tree dumps in tracing and debugging.

## Risks
The constructor contract is implicit: empty or unsorted document arrays are not supported by the encoder. `bytes()` reports capacity, not size, so it estimates reserved backing storage rather than semantic payload. The immutable chunk vector favors safe sharing but requires full reconstruction for any index update.

## Test/Build Signals
Build coverage is in the clangd index library. Tests should verify memory estimates, exact decompression, iterator traversal, and stability of the 32-byte chunk ABI assumption.
