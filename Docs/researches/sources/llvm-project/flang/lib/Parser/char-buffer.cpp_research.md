# Research: sources/llvm-project/flang/lib/Parser/char-buffer.cpp

## Purpose
This file implements `CharBuffer`, an append-only block-backed character buffer used by parser and prescanner infrastructure to collect cooked text without invalidating earlier storage on every append.

## Important APIs/data structures
- `CharBuffer::FreeSpace(std::size_t &n)` returns writable space in the final block and reports its available capacity.
- `CharBuffer::Claim(std::size_t n)` records bytes written into previously obtained free space.
- `CharBuffer::Put(const char *, std::size_t)` appends raw bytes and returns the starting offset.
- `CharBuffer::Put(const std::string &)` forwards to the raw byte overload.
- `CharBuffer::Marshal() const` flattens all blocks into a single `std::string`.
- Internal state includes `blocks_`, `bytes_`, and `lastBlockEmpty_`; block capacity is provided by `CharBuffer::Block`.

## Control flow
`FreeSpace()` allocates the first block lazily, appends a new block when the current block is full and nonempty, then returns a pointer into the final block. `Put()` loops until the requested byte range is copied, each time asking for free space, limiting the chunk to the remaining input, claiming it, and `memcpy`ing the data. `Marshal()` reserves the known byte count, walks each block in order, appends the live bytes, and checks that the flattened size matches `bytes_`.

## Dependencies
- Depends on `flang/Parser/char-buffer.h` for storage layout.
- Uses `flang/Common/idioms.h` for `CHECK`.
- Uses `<algorithm>`, `<cstddef>`, and `<cstring>` for chunk sizing and byte copies.

## Integration points
- Feeds cooked source storage where parser locations can remain stable as more characters are appended.
- `Marshal()` provides a bridge to APIs that need a contiguous `std::string`.
- Offsets returned by `Put()` can be used by provenance or source mapping code to connect stored bytes to higher-level parse positions.

## Risks
- Callers of `FreeSpace()` must call `Claim()` with the actual written size; overclaiming or forgetting to claim corrupts accounting.
- `Put()` assumes raw byte data and performs no encoding validation.
- `Marshal()` copies all data, so it is unsuitable for high-frequency incremental inspection of large buffers.

## Test/build signals
- Unit tests should cover writes that exactly fill a block, cross block boundaries, and marshal back to the original byte sequence.
- Assertions in `Marshal()` catch internal byte accounting mismatches in debug builds.
- Parser and prescanner tests that exercise large source files provide integration coverage.
