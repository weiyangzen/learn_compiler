# Research: sources/llvm-project/compiler-rt/lib/gwp_asan/tests/compression.cpp

## Purpose
This file exhaustively tests GWP-ASan stack trace compression and decompression behavior.

## Important APIs/Data Structures
Uses `gwp_asan::compression::pack` and `unpack`, local `runPackUnpack`, and `kBytesForLargestVarInt` for maximum varint sizing.

## Control Flow
Tests assert exact encodings for single/multibyte varints and deltas, round-trip ascending/descending/repeated/zig-zag pointer sequences, cover wraparound-adjacent differences, verify malformed varints return zero, and check partial compression when output buffers are too small.

## Dependencies
Depends on `stack_trace_compressor.h`, `tests/harness.h`, `alloca`, and integer limits.

## Integration Points
Protects the trace packing format consumed by `AllocationMetadata` and crash-handler trace accessors.

## Risks
The tests rely on exact byte encodings, so any format change must update both implementation and compatibility expectations. Pointer-width differences affect maximum varint sizing but are accounted for by `sizeof(uintptr_t)`.

## Test/Build Signals
Passing tests signal trace compression is lossless for valid buffers and safely fails on malformed or insufficient input.
