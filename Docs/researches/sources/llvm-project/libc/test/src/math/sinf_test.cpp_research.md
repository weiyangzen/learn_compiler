# Research: sources/llvm-project/libc/test/src/math/sinf_test.cpp

## Purpose
This file validates LLVM libc's public `sinf` implementation for special values, sampled float inputs, curated bit patterns, small-input behavior, and SDCOMP-26094 regressions.

## Important APIs/Data Structures
- `LIBC_NAMESPACE::sinf(float)` is the function under test.
- `FP_ASSERT` resolves to all-rounding MPFR assertions normally, or single MPFR assertions with tolerance `3` under `LIBC_MATH_HAS_SKIP_ACCURATE_PASS`.
- `FPBits<float>` materializes exact input bit patterns.
- `SDCOMP26094_VALUES` supplies range-reducer stress cases.
- `EXPECT_MATH_ERRNO` checks errno effects for exceptional inputs.

## Control Flow
`SpecialNumbers` checks NaN, signed zeros, infinities, and `EDOM`. `InFloatRange` samples 100,000 raw float encodings, skipping NaN and infinity. `SpecificBitPatterns` tests 36 hard inputs and their negations. `SmallValues` checks that tiny arguments round consistently with `sin(x) ~= x`. `SDCOMP_26094` replays known range-reduction stress values.

## Dependencies
The test includes errno/math/stdint proxy headers, `FPBits`, `src/math/sinf.h`, `FPMatcher`, `Test`, SDCOMP data, and MPFR utilities.

## Integration Points
It is the primary public API accuracy test for `sinf` and complements `sinf_float_test.cpp`, which targets the lower-level evaluator. It also shares regression inputs with `sincosf` and `sinpif`.

## Risks
Relaxed skip-accurate builds do not require signed negative zero preservation and use a wider tolerance. The raw-bit sweep is sampled, not exhaustive. The test checks errno after special cases but does not deeply inspect floating-point exception flags for all cases.

## Test/Build Signals
Passing confirms public `sinf` special-case semantics, MPFR agreement across sampled and curated inputs, small-value handling, and SDCOMP-26094 coverage. Failures usually isolate public wrapper behavior or float range reduction.
