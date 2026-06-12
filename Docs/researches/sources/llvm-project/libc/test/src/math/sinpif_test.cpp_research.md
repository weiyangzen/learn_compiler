# Research: sources/llvm-project/libc/test/src/math/sinpif_test.cpp

## Purpose
This file validates the public float `sinpif` API, including special values, exact bit-pattern regressions, small inputs, SDCOMP-26094 cases, and signed-zero results for integer arguments.

## Important APIs/Data Structures
- `LIBC_NAMESPACE::sinpif(float)` computes `sin(pi * x)`.
- `FPBits<float>` creates exact inputs from `uint32_t` literals.
- `SDCOMP26094_VALUES` supplies range-reducer stress inputs.
- `EXPECT_MPFR_MATCH_ALL_ROUNDING` compares against MPFR `Sinpi`.
- `EXPECT_MATH_ERRNO` checks `EDOM` for infinities.

## Control Flow
`SpecialNumbers` covers NaN, signed zero, and infinities. `SpecificBitPatterns` iterates 36 raw float patterns and their negations. `SmallValues` checks two tiny values. `SDCOMP_26094` replays known difficult inputs. `SignedZeros` verifies integer arguments produce a zero with the sign matching the input sign.

## Dependencies
The test includes errno macros, `src/math/sinpif.h`, FP matchers, SDCOMP data, MPFR utilities, and `hdr/stdint_proxy.h`.

## Integration Points
It is the main float `sinpi` public API test and shares hard input data with `sinf` and `sincosf`. The signed-zero checks specifically protect the mathematical contract for integral arguments.

## Risks
There is no broad sampled raw-bit sweep in this file, so coverage depends on curated patterns and SDCOMP data. Signed-zero assertions use large literals that rely on exact float representability after conversion.

## Test/Build Signals
Passing confirms MPFR agreement for curated `sin(pi*x)` inputs, correct errno for infinities, and correct signed-zero behavior for positive and negative integer arguments.
