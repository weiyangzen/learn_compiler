# Research: sources/linux/arch/mips/math-emu/dp_tlong.c

## Purpose
- Converts a double-precision value to a 64-bit integer according to the active rounding mode.

## Important APIs/Data Structures
- `ieee754dp_tlong()` is the 64-bit counterpart to `dp_tint.c`, including residue/round/sticky handling and invalid/inexact signaling.
- It uses helper constructors like `ieee754di_overflow()` and `ieee754di_indef()` for exceptional outputs.

## Control Flow
- The function rejects NaN/infinity early, handles the one exact `-2^63` corner case, shifts or rounds the mantissa toward integer form, checks for post-round overflow, and returns the signed result.

## Dependencies
- Depends on shared double-precision helper macros and CSR state.

## Integration Points
- Used by `cp1emu.c` for `cvt.l.d` and the long-integer round/trunc/floor/ceil variants.

## Risks
- The `-2^63` special case and overflow-after-rounding path are easy to mishandle.

## Test/Build Signals
- Tests should stress all rounding modes, the exact `-2^63` case, and large magnitudes near 64-bit overflow.
