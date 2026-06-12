# Research: sources/llvm-project/libc/test/src/math/sincosf_test.cpp

## Purpose
This file validates the single-precision `sincosf` implementation, including special values, broad raw-bit sampling, curated hard-to-round patterns, and SDCOMP-26094 range-reduction regressions.

## Important APIs/Data Structures
- `LIBC_NAMESPACE::sincosf(float, float *, float *)` writes both sine and cosine.
- `LlvmLibcSinCosfTest` is an `FPTest<float>` fixture with constants such as `aNaN`, `inf`, and `neg_inf`.
- `FPBits<float>` materializes exact 32-bit test inputs.
- `SDCOMP26094_VALUES` supplies known range-reducer stress cases.
- `EXPECT_SINCOS_MATCH_ALL_ROUNDING` compares both outputs to MPFR under four rounding modes.

## Control Flow
`SpecialNumbers` checks NaN, signed zero, and infinities, including `EDOM` for infinite inputs. `InFloatRange` samples the entire `uint32_t` encoding space with 1,001 steps, testing both `x` and `-x`. `SpecialValues` checks 43 named bit patterns, again with both signs. `SDCOMP_26094` walks the external regression vector for positive and negative arguments.

## Dependencies
The test uses errno and math macros, `stdint_proxy`, `FPBits`, optimization macros, `src/math/sincosf.h`, LLVM libc matchers, MPFR utilities, and `test/src/math/sdcomp26094.h`.

## Integration Points
It sits on the float trigonometric accuracy path and directly covers the combined `sincosf` entry point. It also links the implementation to shared SDCOMP regression data used by related `sinf` and `sinpif` tests.

## Risks
The range sweep is sampled, so exhaustive float correctness is not guaranteed. The test assumes separate `sin` and `cos` pointer writes and does not cover aliasing. `LIBC_MATH_HAS_SKIP_ACCURATE_PASS` permits a relaxed tolerance, which can hide small accuracy regressions in relaxed builds.

## Test/Build Signals
Passing confirms special-value semantics, errno behavior for infinities, MPFR agreement for sampled and curated inputs, and preservation of known SDCOMP-26094 fixes for both sine and cosine outputs.
