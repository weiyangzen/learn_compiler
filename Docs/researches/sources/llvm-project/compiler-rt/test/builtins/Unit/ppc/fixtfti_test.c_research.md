# Research: sources/llvm-project/compiler-rt/test/builtins/Unit/ppc/fixtfti_test.c

## Purpose
This file is the driver for testing `__fixtfti`, the signed conversion from PowerPC IBM double-double `long double` to `__int128_t`. It consumes the shared test table from `fixtfti_test.h` and checks the full 128-bit result bit pattern.

## Important APIs/Data Structures
- `ldUnion`: local union overlaying `long double ld`, `double d[2]`, and `unsigned long long ull[2]`.
- `__int128_t __fixtfti(long double)`: external builtin under test.
- `testList` and `numTests`: imported from `fixtfti_test.h`.
- `__uint128_t expectedResult, computedResult`: unsigned form is used to compare the exact two's-complement bit pattern of signed 128-bit results.

## Control Flow
`main` loops over every `testList` entry. It places the high and low double inputs into `ldInput.d[0]` and `ldInput.d[1]`, reads the expected 128-bit value, calls `__fixtfti(ldInput.ld)`, casts the signed result to `__uint128_t`, and compares bit patterns. On failure it prints the input and expected/computed high and low 64-bit halves, then exits with `1`.

## Dependencies
- The source includes `<stdint.h>`, `<stdio.h>`, and `fixtfti_test.h`.
- The lit metadata contains both `UNSUPPORTED: target-is-powerpc64le` and `REQUIRES: target-is-powerpc64le`, which makes the test effectively unschedulable as written.
- When enabled, it links against `%librt` and relies on compiler support for `__int128_t`.

## Integration Points
The file is paired with `fixtfti_test.h`, which owns the generated test vectors. Together they validate the compiler-rt conversion helper for signed 128-bit integer conversions from IBM double-double `long double`.

## Risks
- The contradictory lit directives are a major coverage risk: the intended PowerPC64LE conversion test may never run.
- `ldUnion.d[0]` is documented as the high double and `d[1]` as the low double, so ABI layout assumptions are central.
- Casting the signed result to unsigned is intentional for bit comparison, but readers must not interpret all expected values as positive magnitudes.

## Test/Build Signals
If the lit gating is corrected or bypassed, success is a zero exit code after all imported vectors pass. Failure output starts with `Error for __fixtfti` and prints expected/computed `__int128_t` as two 64-bit hexadecimal halves.
