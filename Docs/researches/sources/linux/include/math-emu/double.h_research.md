# Research: sources/linux/include/math-emu/double.h

## Purpose

This header defines IEEE double-precision layout and soft-fp operation macros for the math emulator. It maps the generic soft-fp machinery onto double precision by declaring bit widths, exponent bias, NaN/implicit/overflow bits, raw packing unions, and per-word-count operation aliases.

## Important APIs/Data Structures

- Double constants: `_FP_FRACTBITS_D`, `_FP_FRACBITS_D` (`53`), `_FP_FRACXBITS_D`, `_FP_WFRACBITS_D`, `_FP_WFRACXBITS_D`, `_FP_EXPBITS_D` (`11`), `_FP_EXPBIAS_D` (`1023`), and `_FP_EXPMAX_D` (`2047`).
- Bit masks: `_FP_QNANBIT_D`, `_FP_IMPLBIT_D`, and `_FP_OVERFLOW_D`.
- `union _FP_UNION_D`: overlays a native `double` with sign, exponent, and fraction bitfields. It has separate layouts for big-endian and little-endian targets and separate one-word versus two-word fraction representations.
- Public soft-fp macros: `FP_DECL_D`, `FP_UNPACK_RAW_D`, `FP_UNPACK_D`, `FP_PACK_D`, pointer variants, arithmetic operations (`FP_ADD_D`, `FP_SUB_D`, `FP_MUL_D`, `FP_DIV_D`, `FP_SQRT_D`), comparisons, integer conversions, sign negation, and signaling-NaN test.
- Internal routing: macros select `_FP_*_1` operations when `_FP_W_TYPE_SIZE >= 64` and `_FP_*_2` operations when the word size is smaller than 64.

## Control Flow

The preprocessor first rejects targets whose `_FP_W_TYPE_SIZE` is below 32. It then chooses the representation size: two machine words for word sizes below 64 bits, one machine word for 64-bit-or-larger words. Unpack macros read raw native double bits through `union _FP_UNION_D`, then canonical unpack wrappers call `_FP_UNPACK_CANONICAL()` to classify and normalize. Pack macros call `_FP_PACK_CANONICAL()` before writing raw fields back into a native double or pointer destination, unless `FP_INHIBIT_RESULTS` suppresses pointer-result writes.

Arithmetic and comparison macros are dispatch shims. They do not implement double arithmetic directly; they bind the double format tag `D` and selected fraction word count to generic soft-fp operations such as `_FP_ADD`, `_FP_MUL`, `_FP_DIV`, and `_FP_CMP`.

## Dependencies

The header depends on generic soft-fp definitions visible to the includer: `_FP_W_TYPE_SIZE`, `_FP_W_TYPE`, `_FP_WORKBITS`, `_FP_DECL`, `_FP_UNPACK_CANONICAL`, `_FP_PACK_CANONICAL`, `_FP_ADD`, `_FP_SUB`, `_FP_MUL`, `_FP_DIV`, `_FP_SQRT`, conversion/comparison helpers, endian macros, and the one-word/two-word raw pack/unpack operations defined by the fraction operation headers.

## Integration Points

Architecture math-emulation code includes this file when it needs double-precision soft-fp operations. It integrates with `op-1.h` and `op-2.h` through the selected `_FP_*_1` or `_FP_*_2` macros, and with generic soft-fp classification/rounding through the `FP_*_D` macro surface. Endianness-specific bitfield definitions are the boundary between native binary representation and canonical soft-fp state.

## Risks

- Bitfield layout depends on compiler, endian, and packing assumptions; incorrect configuration corrupts pack/unpack behavior.
- The one-word/two-word split changes macro expansion substantially across architectures.
- Pointer packing macros honor `FP_INHIBIT_RESULTS`; callers must understand when result writes are suppressed.
- All arithmetic is macro-expanded and relies on many external soft-fp definitions, making compile errors dense when include order or target definitions are wrong.

## Test/Build Signals

Build signals include successful compilation on both 32-bit-word and 64-bit-word configurations. Behavioral tests should cover raw pack/unpack round trips for normal numbers, zero, infinity, quiet/signaling NaNs, subnormals, and signed values. Arithmetic tests should compare `FP_ADD_D`, `FP_SUB_D`, `FP_MUL_D`, `FP_DIV_D`, `FP_SQRT_D`, comparisons, and integer conversions against IEEE double expectations under the configured rounding mode.
