# Research: sources/llvm-project/libc/src/__support/math/log2f16.h

## Purpose
Implements the float16 `math::log2f16(float16)` support function when float16 is available.

## Important APIs/data structures
The public API is `LIBC_INLINE float16 log2f16(float16 x)`, gated by `LIBC_TYPES_HAS_FLOAT16`. `log2f16_internal` defines an `ExceptValues<float16, N_LOG2F16_EXCEPTS>` table for hard-to-round inputs. The main algorithm uses `FPBits<float16>`, tables from `expxf16_internal` such as `LOG2F_F` and `ONE_OVER_F_F`, and a small float polynomial for `log2(1 + d/f)`.

## Control flow
The function first handles NaNs, zeros, one, infinities, and negative inputs. If the accurate-pass table is enabled, it checks hard-to-round values. It normalizes subnormals, extracts the leading mantissa bits to choose a table entry, forms `v = 1.mant * (1/f) - 1`, evaluates the polynomial in float, adds the exponent contribution, and casts back to float16.

## Dependencies
It includes float16 feature macros, `expxf16_utils.h`, errno/fenv macros, FPUtil fenv/FPBits/polynomial/cast/except-value/multiply-add utilities, common/config/optimization macros, and CPU feature macros.

## Integration points
This header shares the compact float16 exponential/log table infrastructure with other half-precision elementary functions. Its exception table varies between FMA and non-FMA float targets.

## Risks
The half-precision format leaves little margin: table index selection, subnormal normalization, and the hard-to-round table must remain synchronized with the polynomial and FMA configuration. Domain and pole handling should match the wider log functions.

## Test/build signals
Build only when `LIBC_TYPES_HAS_FLOAT16` is enabled. Tests should cover all 16-bit encodings if possible, especially subnormals, zero, one, negative values, infinities, NaNs, and the FMA-dependent exception-table inputs.
