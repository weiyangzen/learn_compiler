# Research: sources/llvm-project/clang-tools-extra/clangd/RIFF.h

## Purpose
`RIFF.h` declares clangd's minimal RIFF container abstraction. It documents the chunk and file layout and exposes helpers for reading and writing binary chunk streams without imposing semantics on chunk contents.

## Important APIs/Data Structures
`FourCC` is a `std::array<char, 4>` identifying chunks and file types. `fourCC()` converts a four-character string literal into a `FourCC`, while `fourCCStr()` views a `FourCC` as an LLVM string reference.

`Chunk` contains `ID` and borrowed `Data`. `File` contains a `Type` and ordered `Chunks`. Equality operators compare structural contents. The declared APIs are `readChunk()`, `operator<<` for `Chunk`, `readFile()`, and `operator<<` for `File`.

## Control Flow
Callers parse by passing a `StringRef` stream to `readChunk()` or a whole buffer to `readFile()`. `readChunk()` mutates the stream reference to remove consumed bytes, which supports loops over a container body. Callers serialize by streaming chunks or files to an `llvm::raw_ostream`.

The header-level documented layout is: chunk ID, 32-bit little-endian length, data bytes, optional padding byte; a RIFF file is a root `RIFF` chunk whose data starts with a four-byte file type followed by child chunks.

## Dependencies
The header depends on LLVM `StringRef` and `Error`, plus standard `array`. It also uses `std::vector` and `std::tie` in declarations/inline operators via transitive standard includes, so include hygiene should be watched if this file is isolated further.

## Integration Points
This header is a low-level utility for clangd binary serialization, especially index serialization. Higher layers define file type values, chunk IDs, schema versions, and chunk payload encodings while relying on this header for framing.

## Risks
The API intentionally uses borrowed `StringRef` data, so object lifetime is not owned by `Chunk` or `File`. FourCC helpers assume exactly four payload characters plus a null terminator at compile time. Because chunk semantics are external, consumers must validate required chunks, duplicate chunks, version chunks, and payload formats themselves.

The header does not define limits for chunk count, payload size, or total file size. Those constraints must be enforced by callers or by the implementation when needed.

## Test/Build Signals
Compile signals include missing standard includes if transitive dependencies change and mismatches with `RIFF.cpp` definitions. Unit tests should exercise FourCC helpers, equality, one-chunk and multi-chunk parsing, stream advancement, serialization shape, padding, and error propagation for malformed containers.
