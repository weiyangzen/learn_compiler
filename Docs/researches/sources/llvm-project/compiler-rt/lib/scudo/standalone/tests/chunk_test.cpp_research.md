# Research: sources/llvm-project/compiler-rt/lib/scudo/standalone/tests/chunk_test.cpp

## Purpose
`chunk_test.cpp` death-tests Scudo chunk header storage, loading, checksum validation, and corruption detection.

## Important APIs and Data Structures
The file uses `Chunk::UnpackedHeader`, `Chunk::PackedHeader`, `Chunk::getHeaderSize`, `Chunk::storeHeader`, `Chunk::loadHeader`, and `Chunk::isValid`. Constants include a valid cookie and an invalid cookie. `initChecksum` selects hardware CRC32 when available.

## Control Flow
`ChunkBasic` allocates raw memory with room for a chunk header and payload, stores an empty header using the valid cookie, writes payload bytes, loads the header, checks validity with the valid and invalid cookies, and expects death when loading with the invalid cookie. `CorruptHeader` repeats setup and then flips bits in each header byte, expecting `loadHeader` to terminate for each corrupted byte before restoring it.

## Dependencies
The file includes the Scudo unit-test harness, `chunk.h`, and `<stdlib.h>`.

## Integration Points
Chunk headers are central to Scudo allocation and deallocation validation. Fatal paths from corrupted or invalid headers flow into the reporting layer, so this test also indirectly exercises report/death behavior.

## Risks
The test uses `malloc` directly for backing memory, so it focuses on header algorithms rather than allocator integration. Death-test behavior depends on the test harness correctly isolating fatal calls.

## Test and Build Signals
The tests run under `ScudoChunkDeathTest`. Passing indicates chunk headers can be stored and validated and that wrong cookies or byte-level header corruption are fatal.
