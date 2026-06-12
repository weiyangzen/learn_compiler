# Research: sources/llvm-project/clang-tools-extra/clangd/RIFF.cpp

## Purpose
`RIFF.cpp` implements a small RIFF binary container reader/writer used by clangd for versioned binary data formats such as serialized index files. It handles chunk framing, little-endian length fields, padding, root container validation, and streaming serialization.

## Important APIs/Data Structures
The file implements `riff::readChunk()`, `operator<<(raw_ostream &, const Chunk &)`, `riff::readFile()`, and `operator<<(raw_ostream &, const File &)`. `Chunk` carries a four-byte ID and borrowed data bytes. `File` carries a four-byte type and a vector of chunks.

`readChunk()` consumes from an input `StringRef` by reference, updating it to point after the parsed chunk. `readFile()` parses the outer `RIFF` chunk, extracts the file type from its data, and parses remaining chunk data into `File::Chunks`.

## Control Flow
Chunk reading validates that at least eight header bytes exist, copies the four-byte ID, reads the little-endian 32-bit length, checks for truncation, slices the payload, advances the stream, and consumes a zero padding byte for odd-length payloads when present. Errors are returned as `llvm::Error` values via clangd logging/error helpers.

Chunk writing emits ID, little-endian length, data, and a zero padding byte for odd-length payloads. File reading delegates to `readChunk()`, verifies the root ID is `RIFF`, ensures the root data has a four-byte type, then repeatedly reads child chunks from the root body. File writing computes the outer data length and serializes the root `RIFF` chunk manually to avoid copying nested chunk data.

## Dependencies
The file depends on `RIFF.h`, `support/Logger.h` for formatted error creation, and `llvm/Support/Endian.h` for little-endian integer I/O. It uses `llvm::StringRef`, `llvm::Expected`, `llvm::raw_ostream`, and standard copying.

## Integration Points
`RIFF.h` is listed in clangd's build and is referenced by index serialization paths that need a compact binary container. Consumers can skip unknown chunks based on the ID/length structure, while clangd-specific serialization layers define the meaning of file types and chunk IDs outside this file.

## Risks
`Chunk::Data` is a `StringRef` into the original input buffer, so parsed files require the backing bytes to outlive the `File`. `readChunk()` only checks padding when an odd-length chunk has a following byte; a final odd chunk with missing padding is accepted by this implementation. Length fields are 32-bit on disk but `raw_ostream` writes from `size_t` after truncating through `write32le`, so oversized payloads would not be representable safely.

Malformed files can trigger early errors for short headers, truncated data, nonzero padding, non-`RIFF` roots, and too-short root chunks. Unknown chunks are not errors by design.

## Test/Build Signals
`RIFFTests.cpp` is the expected direct unit-test signal. Tests should cover round-tripping, odd-length padding, nonzero padding rejection, short headers, truncated chunks, non-`RIFF` roots, short root data, multiple child chunks, unknown chunk preservation, and borrowed-buffer lifetime assumptions. Build failures are likely from LLVM endian or error API changes.
