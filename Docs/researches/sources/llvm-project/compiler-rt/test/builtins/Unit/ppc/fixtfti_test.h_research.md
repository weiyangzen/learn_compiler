# Research: sources/llvm-project/compiler-rt/test/builtins/Unit/ppc/fixtfti_test.h

## Purpose
This header supplies the test-vector corpus for `__fixtfti`, the signed conversion from PowerPC IBM double-double `long double` to 128-bit integer. It is data-heavy by design and keeps the conversion driver source small.

## Important APIs/Data Structures
- `#define INIT_U128(HI, LO) (((__uint128_t) (HI) << 64) | (LO))`: constructs a 128-bit expected bit pattern from two 64-bit halves.
- `struct testCase { double hiInput; double loInput; __uint128_t result128; }`: one double-double input and expected conversion output.
- `struct testCase testList[]`: large vector table generated across many double exponents and sign combinations.
- `static const int numTests = sizeof(testList) / sizeof(struct testCase)`: exported count for the driver loop.

## Control Flow
The header has no executable control flow. Its comments describe vector generation: choose random high-double mantissas for each double exponent, choose low-double exponents far enough below the high component to satisfy double-double constraints, then generate sign combinations. The included driver iterates over `testList`.

## Dependencies
- The header assumes the including translation unit has `__uint128_t` support.
- It depends on C hex floating literals to encode exact double components.
- It is intended to be included by `fixtfti_test.c`, which provides standard headers and the call to `__fixtfti`.

## Integration Points
This file is the authoritative expected-result table for the signed 128-bit conversion test. Its `hiInput` and `loInput` fields align with `ldUnion.d[0]` and `ldUnion.d[1]` in the driver.

## Risks
- As a generated or semi-generated table, maintenance errors are hard to spot by inspection; the comments documenting generation strategy are important.
- Expected results are stored as unsigned bit patterns, including negative signed results in two's-complement form.
- The data is ABI-specific to IBM double-double layout and should not be reused for unrelated `long double` formats.

## Test/Build Signals
The header itself does not build independently. Its signal is indirect: `fixtfti_test.c` should compile with the table, iterate `numTests`, and report any mismatch between `result128` and `__fixtfti` output.
