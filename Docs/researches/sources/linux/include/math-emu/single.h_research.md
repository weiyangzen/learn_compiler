# Research: sources/linux/include/math-emu/single.h

## Purpose
This header defines IEEE single-precision soft-fp support. It describes the binary32 layout and exposes single-precision public operation macros that route through the generic soft-fp machinery.

## Important APIs/Data Structures
- `_FP_FRACBITS_S`, `_FP_EXPBITS_S`, `_FP_EXPBIAS_S`, and `_FP_EXPMAX_S` encode the single-precision format.
- `_FP_QNANBIT_S`, `_FP_IMPLBIT_S`, and `_FP_OVERFLOW_S` identify the quiet-NaN bit, implicit significand bit, and rounding overflow bit.
- `union _FP_UNION_S` overlays `float` with endian-sensitive sign, exponent, and fraction bitfields.
- Public wrappers include `FP_DECL_S`, `FP_UNPACK_S`, `FP_PACK_S`, `FP_ADD_S`, `FP_SUB_S`, `FP_MUL_S`, `FP_DIV_S`, `FP_SQRT_S`, `FP_CMP_S`, `FP_TO_INT_S`, and `FP_FROM_INT_S`.

## Control Flow
Callers declare a one-word soft-fp variable, unpack a `float`, operate using the generic macros, and pack the result. Raw unpack/pack macros move bits through `union _FP_UNION_S`; canonical unpack classifies the value and normalizes the fraction, while canonical pack rounds and handles exceptional output classes.

## Dependencies
The header requires `_FP_W_TYPE_SIZE >= 32` and depends on the generic soft-fp infrastructure in `soft-fp.h` and `op-common.h`. Endian macros are required for the bitfield order. Target code must provide suitable single-precision multiplication and division meat through `_FP_MUL_MEAT_S` and `_FP_DIV_MEAT_S`.

## Integration Points
This is the precision layer used by architecture emulation routines implementing compiler helper functions or kernel software floating-point paths for `float`. It provides stable macro names that source files can combine with exception setup from `soft-fp.h`.

## Risks
The representation assumes IEEE binary32 and a compatible compiler bitfield layout. Macro arguments are not type-safe and may be evaluated in contexts with hidden side effects. Incorrect endian or word-size setup corrupts raw packing. Missing exception definitions can make the arithmetic appear to succeed while omitting status reporting.

## Test/Build Signals
Compilation should fail intentionally for `_FP_W_TYPE_SIZE < 32`. Runtime validation should include binary32 edge cases: subnormals, signed zeros, NaNs, infinities, rounding modes, integer conversions, and pointer pack suppression via `FP_INHIBIT_RESULTS`.
