# Research: sources/linux/tools/perf/util/blake2s.c

## Purpose
Implements the BLAKE2s compression, update, and finalization routines used by perf code needing a compact hash/PRF implementation.

## Important APIs/Data Structures
Public APIs are `blake2s_update()` and `blake2s_final()`, operating on `struct blake2s_ctx` from the header. Internal helpers include `ror32()`, endian conversion helpers, `blake2s_increment_counter()`, `blake2s_compress()`, and `blake2s_set_lastblock()`. `blake2s_sigma` stores the ten round message permutations.

## Control Flow
`blake2s_update()` fills any partial block, compresses full blocks while leaving the final partial/full block buffered, and updates `buflen`. `blake2s_final()` marks the last block, zero-pads the remaining buffer, compresses using the actual buffered byte count, converts state words to little endian, copies `outlen` bytes, and wipes the context.

## Dependencies
It depends on `blake2s.h` for context/IV definitions and Linux kernel helpers for endian conversion, `ARRAY_SIZE`, `DIV_ROUND_UP`, and `unlikely`.

## Integration Points
Consumers initialize with `blake2s_init()` or `blake2s_init_key()` from the header, stream input through `blake2s_update()`, and complete with `blake2s_final()`. The implementation is self-contained and does not use perf session state.

## Risks
The code assumes callers provide valid output lengths and key lengths; there is no runtime validation against BLAKE2s maximums. The compression counter uses a 64-bit split into two `u32` values and must be incremented by the exact bytes being compressed. Endianness helpers are essential for cross-platform deterministic digests.

## Test/Build Signals
Build requires kernel-style endian and utility macros. Correctness should be validated with known BLAKE2s test vectors, including empty input, one-block input, multi-block input, keyed input, and truncated output lengths.
