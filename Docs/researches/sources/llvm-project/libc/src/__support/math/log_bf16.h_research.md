# Research: sources/llvm-project/libc/src/__support/math/log_bf16.h

## Purpose
Implements `math::log_bf16(bfloat16)`, a bfloat16 natural logarithm support routine using float arithmetic and compact lookup tables.

## Important APIs/data structures
The public API is `LIBC_INLINE bfloat16 log_bf16(bfloat16 x)`. Local constants include bfloat16/float lookup tables for reciprocal mantissa reduction and logarithm values, accessed through `FPBits<bfloat16>`. The algorithm uses `fputil::cast`, `multiply_add`, and float polynomial evaluation.

## Control flow
The function classifies zero, one, infinities, NaNs, and negative inputs first, raising fenv/errno for pole or domain cases. A non-FMA hard-to-round value has a direct return. Subnormal inputs are normalized, the mantissa is reduced with a table reciprocal, a polynomial approximates `log(1 + d/f)`, and the exponent contribution is combined with `log(2)` before casting the float result to bfloat16.

## Dependencies
It includes FPUtil `FPBits`, `bfloat16`, cast, and multiply-add support, plus common/config/optimization and CPU feature macros. It also uses errno/fenv behavior through FPUtil exception helpers referenced in the implementation.

## Integration points
This is the bfloat16-specific natural log implementation used by bf16 math entry points. It mirrors the float16 log structure but targets bfloat16 layout and rounding.

## Risks
Bfloat16 has a short mantissa and wide exponent, so table quantization and final cast dominate accuracy. The non-FMA special case indicates target-specific rounding sensitivity that tests must preserve.

## Test/build signals
Tests should cover all bfloat16 categories: zeros, subnormals, normals around one, negative inputs, infinities, quiet/signaling NaNs, and the non-FMA hard-to-round bit pattern. Compare results across FMA and non-FMA builds.
