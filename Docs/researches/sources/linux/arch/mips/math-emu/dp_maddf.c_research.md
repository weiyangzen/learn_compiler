# Research: sources/linux/arch/mips/math-emu/dp_maddf.c

## Purpose
- Implements fused-style multiply-add and its sign variants for double precision within the software IEEE754 layer.

## Important APIs/Data Structures
- Internal `_dp_maddf()` builds a 128-bit intermediate product and combines it with the addend using explicit sign-negation flags such as `MADDF_NEGATE_PRODUCT` and `MADDF_NEGATE_ADDITION`.
- `ieee754dp_maddf()`, `ieee754dp_msubf()`, `ieee754dp_madd()`, `ieee754dp_msub()`, `ieee754dp_nmadd()`, and `ieee754dp_nmsub()` are thin wrappers over that engine.

## Control Flow
- The core path resolves exceptional classes, normalizes inputs, multiplies mantissas into a 128-bit accumulator, aligns the addend, performs signed addition/subtraction, renormalizes, shifts back to the formatter width, and emits the final rounded result.

## Dependencies
- Depends heavily on the shared double-precision macros, exception helpers, and the local `srl128()` utility for 128-bit shifting.

## Integration Points
- Used by `cp1emu.c` for MIPS R6 multiply-add family instructions in double precision.

## Risks
- This is one of the harder numerical paths: 128-bit alignment, sticky behavior, and sign-selection bugs are difficult to detect without targeted tests.

## Test/Build Signals
- Validation should emphasize cancellation, extreme exponents, NaN propagation, and all six sign variants.
