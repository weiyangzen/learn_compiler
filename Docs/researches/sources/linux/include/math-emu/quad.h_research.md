# Research: sources/linux/include/math-emu/quad.h

## Purpose
This header defines the IEEE quad-precision soft-fp format contract. It maps a 113-bit significand and 15-bit exponent into the generic soft-fp machinery, choosing either a four-limb representation on 32-bit words or a two-limb representation on 64-bit words.

## Important APIs/Data Structures
- `_FP_FRACBITS_Q`, `_FP_EXPBITS_Q`, `_FP_EXPBIAS_Q`, and `_FP_EXPMAX_Q` describe binary128 layout.
- `_FP_QNANBIT_Q`, `_FP_IMPLBIT_Q`, and `_FP_OVERFLOW_Q` identify important significand bits for NaN, implicit leading bit, and rounding overflow handling.
- `union _FP_UNION_Q` overlays `long double` with endian-sensitive sign, exponent, and fraction bitfields.
- Public macros such as `FP_DECL_Q`, `FP_UNPACK_Q`, `FP_PACK_Q`, `FP_ADD_Q`, `FP_MUL_Q`, `FP_DIV_Q`, `FP_SQRT_Q`, `FP_CMP_Q`, `FP_TO_INT_Q`, and `FP_FROM_INT_Q` bind the generic operations to quad precision.

## Control Flow
Client code declares quad temporaries with `FP_DECL_Q`, unpacks raw or pointed `long double` values, and then calls the operation wrappers. The wrapper selected by `_FP_W_TYPE_SIZE` determines whether the generic operation uses two or four limbs. Packing performs canonical rounding and writes back through the corresponding raw union layout unless `FP_INHIBIT_RESULTS` suppresses pointer writes.

## Dependencies
This file assumes `_FP_W_TYPE_SIZE`, `_FP_W_TYPE`, `_FP_WORKBITS`, and the generic macros from `soft-fp.h`/`op-common.h`. It relies on byte-order macros to define the bitfield layout. Multiplication and division meat for `Q` must be supplied by the target machine or by included operation helpers.

## Integration Points
The header is included by soft-fp implementation files that need quad/binary128 arithmetic, conversion, or comparison. It provides the precision-specific bridge from C-visible `long double` storage to generic soft-fp internals and is normally paired with architecture-specific exception and rounding definitions.

## Risks
The union assumes the local `long double` representation is compatible with the expected binary128 layout; that is architecture-sensitive. Bitfield packing and endian ordering are fragile across compilers and ABIs. The two-limb versus four-limb split must match `_FP_W_TYPE_SIZE`; a wrong machine definition breaks fraction shifts and high-bit tests. Quad support is also sensitive to missing `_FP_MUL_MEAT_Q` and `_FP_DIV_MEAT_Q` implementations.

## Test/Build Signals
Build success requires a target with `_FP_W_TYPE_SIZE >= 32` and the required limb macros. Tests should instantiate both 32-bit-word and 64-bit-word configurations where possible, validate binary128 NaN/inf/subnormal packing, and exercise conversions between quad, integer, and narrower formats.
