# Research: sources/llvm-project/libc/src/__support/HashTable/sse2/bitmask_impl.inc

## Purpose
Implements hash table control-byte group operations using SSE2 SIMD instructions.

## Important APIs/Data Structures
It defines `BitMask` as a 16-bit one-bit-per-lane mask, `IteratableBitMask`, and `Group` containing `__m128i data`. Group APIs include unaligned/aligned load, `match_byte`, `mask_available`, and `occupied`.

## Control Flow
`match_byte` broadcasts the target byte, compares all 16 lanes with `_mm_cmpeq_epi8`, and extracts a lane mask with `_mm_movemask_epi8`. `mask_available` extracts high bits directly from control bytes. `occupied` inverts available bits.

## Dependencies
It depends on `<immintrin.h>` and config macros, and is selected by `bitmask.h` under SSE2 explicit SIMD optimization.

## Integration Points
The SSE2 backend accelerates `HashTable` probing and iteration on x86 targets where SIMD is enabled.

## Risks
`occupied` casts `~mask_available().word` to uint16_t through aggregate initialization, relying on truncation to 16 lanes. Aligned loads require properly aligned control storage, which `table.h` is designed to provide for iteration.

## Test/Build Signals
Tests should compare SIMD and generic lookup/insert behavior, verify masks for all 16 lanes, and run with unaligned control addresses for probe loads.
