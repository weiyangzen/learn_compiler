# Research: sources/gcc/libstdc++-v3/src/c++17/ryu/f2s_intrinsics.h

## Purpose
Provides 32-bit-oriented helper routines for Ryu `float` formatting, reusing the double cached-power tables when possible and avoiding wider arithmetic than necessary.

## Important APIs/Data Structures
- Bit-count macros: `FLOAT_POW5_INV_BITCOUNT`, `FLOAT_POW5_BITCOUNT`.
- Divisibility helpers: `pow5factor_32`, `multipleOfPowerOf5_32`, `multipleOfPowerOf2_32`.
- Core multiply/shift helper: `mulShift32`.
- Cached-power wrappers: `mulPow5InvDivPow2`, `mulPow5divPow2`.

## Control Flow
The header first decides whether to use dedicated float tables or derive data from the double tables. It then defines small divisibility helpers and a multiply/shift kernel specialized for a 32-bit significand times a 64-bit cached factor. The wrapper functions choose the correct table source for inverse or forward powers of five.

## Dependencies
- Can operate with `RYU_FLOAT_FULL_TABLE`, `RYU_OPTIMIZE_SIZE`, or the default reuse of `DOUBLE_POW5_*` tables.
- Shares constants and helper expectations with the double Ryu headers.

## Integration Points
`f2s.c` uses these helpers for every rescaling step. The file forms the bridge between float-specific conversion code and the shared cached-power infrastructure originally defined for the double path.

## Risks
- Table-source conditionals create three behaviorally equivalent but distinct runtime paths.
- Shift handling for `shift >= 64` exists specifically to support `s2f`, so unrelated refactors could remove a required edge case.
- Assumes output fits in 32 bits after shifting.

## Test/Build Signals
- Build behavior changes with `RYU_FLOAT_FULL_TABLE`, `RYU_OPTIMIZE_SIZE`, and `RYU_32_BIT_PLATFORM`.
- Comments document codegen motivations, indicating performance-sensitive behavior that should be benchmarked after modification.
