# Research: sources/linux/lib/zstd/common/bits.h

## Purpose
`bits.h` provides small inline bit-manipulation primitives used across Zstd, including count-leading/trailing-zero helpers, common-byte counting, high-bit lookup, and right rotations.

## Important APIs/Data Structures
- `ZSTD_countTrailingZeros32/64()` and fallback De Bruijn implementations.
- `ZSTD_countLeadingZeros32/64()` and fallback De Bruijn implementations.
- `ZSTD_NbCommonBytes()` counts matching low or high bytes depending on endian.
- `ZSTD_highbit32()` returns the index of the highest set bit.
- `ZSTD_rotateRight_U64/U32/U16()` implement circular right shifts.

## Control Flow
Most helpers assert nonzero inputs, choose compiler builtins when available, and otherwise use portable arithmetic/table fallbacks. `ZSTD_NbCommonBytes()` branches on endianness and word size to select leading or trailing zero counts.

## Dependencies
It includes `mem.h` for fixed-width types, endian checks, and word-size helpers. It also relies on `assert()` availability through included/common debug infrastructure in users.

## Integration Points
Entropy parsing in `entropy_common.c` uses `ZSTD_highbit32()` and zero-count helpers. Compression and decompression code elsewhere use these primitives for match length, bitstream parsing, and code table sizing.

## Risks
Many functions require nonzero input; callers must guard zero values or accept assertion/undefined builtin behavior. Builtin availability checks are compiler-specific. Endian behavior in `ZSTD_NbCommonBytes()` must stay consistent with memory compare logic in callers.

## Test/Build Signals
Unit tests should compare fallback and builtin results for representative 32-bit and 64-bit values, rotations by boundary counts, and common-byte counts on little- and big-endian builds where available.
