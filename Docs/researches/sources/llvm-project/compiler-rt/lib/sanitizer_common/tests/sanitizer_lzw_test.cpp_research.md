# Research: sources/llvm-project/compiler-rt/lib/sanitizer_common/tests/sanitizer_lzw_test.cpp

## Purpose
This typed test validates sanitizer LZW compression and decompression helpers across integer element sizes.

## Important APIs/Data Structures
It uses `LzwEncode<T>` and `LzwDecode<T>` with vectors of input symbols and `u64` compressed codes. Test patterns are generated with `MurMur2Hash64Builder`.

## Control Flow
The fixture `Run` generates input data, encodes to a vector, decodes into an oversized output buffer, resizes to the produced end pointer, and compares with the original. Tests cover constant values, incrementing values, incrementing values modulo a small base, and pseudo-random streams with limited unique sets.

## Dependencies
The file depends on `sanitizer_lzw.h`, `sanitizer_hash.h`, GoogleTest, and STL algorithms/iterators.

## Integration Points
LZW helpers are used for compact serialization of sanitizer data streams where deterministic decompression is required.

## Risks
The decoded buffer is allocated at twice the input size, so bugs that expand unexpectedly can show up as pointer or comparison failures. The pseudo-random cases are deterministic but not exhaustive.

## Test/Build Signals
Passing signals that encode/decode round trips hold for `u8`, `u16`, `u32`, and `u64` streams over representative data distributions.
