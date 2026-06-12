# Research: sources/gcc/libstdc++-v3/src/c++17/ryu/d2s_full_table.h

## Purpose
Provides the full precomputed power-of-five lookup tables for Ryu double formatting. These tables trade binary size for simpler and faster runtime scaling during `double` to decimal conversion.

## Important APIs/Data Structures
- `DOUBLE_POW5_INV_BITCOUNT` and `DOUBLE_POW5_BITCOUNT`: scaling metadata.
- `DOUBLE_POW5_INV_TABLE_SIZE` and `DOUBLE_POW5_TABLE_SIZE`: table bounds.
- `DOUBLE_POW5_INV_SPLIT[342][2]`: split reciprocals of powers of five.
- `DOUBLE_POW5_SPLIT[326][2]`: split positive powers of five.

## Control Flow
This header has no executable control flow. It is consumed by arithmetic helpers and conversion code, especially `d2s.c` and `f2s_intrinsics.h`, which index into these arrays with exponent-derived offsets.

## Dependencies
- Standalone data header guarded by `RYU_D2S_FULL_TABLE_H`.
- Designed for the Ryu helpers that expect two-limb `uint64_t` table entries.

## Integration Points
The double conversion path uses these arrays through `mulShiftAll64` and related helpers. The float conversion helpers also reuse the upper halves of the double tables when `RYU_FLOAT_FULL_TABLE` is not enabled.

## Risks
- Any corruption or regeneration mismatch silently breaks rounding correctness.
- Table sizes and bit-count macros must stay synchronized with the arithmetic derivations in `d2s.c` and `d2s_intrinsics.h`.
- The header is large, so it contributes noticeable compile-time and object-size pressure.

## Test/Build Signals
- Selected only when the build does not define the size-optimized Ryu mode.
- The exact table sizes are explicit build-time invariants that downstream code indexes against.
