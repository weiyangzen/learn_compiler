# Research: sources/linux/arch/mips/math-emu/dp_fsp.c

## Purpose
- Converts a single-precision IEEE754 value into double precision.

## Important APIs/Data Structures
- `ieee754dp_fsp()` expands `union ieee754sp` into `union ieee754dp` while preserving NaN payload and sign semantics.
- `ieee754dp_nan_fsp()` helps rebuild a double-precision NaN from single-precision parts.

## Control Flow
- The function decomposes the single input, maps its class into the corresponding double representation, and widens finite mantissas appropriately.

## Dependencies
- Depends on both `ieee754sp.h` and `ieee754dp.h` for class macros and constructors.

## Integration Points
- Used by `cp1emu.c` for `cvt.d.s` and related widening conversions.

## Risks
- NaN payload propagation and denormal handling are the main precision-sensitive areas.

## Test/Build Signals
- Tests should cover infinities, both NaN classes, denormals, and exact finite values that should widen losslessly.
