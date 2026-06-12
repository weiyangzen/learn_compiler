# Research: sources/llvm-project/compiler-rt/test/builtins/Unit/ppc/fixunstfti_test.h

## Purpose

This header is a table-driven fixture for testing `__fixunstfti`, the compiler-rt builtin that converts a PowerPC IBM double-double `long double` value to an unsigned 128-bit integer. It does not contain a standalone test runner; it supplies input/output cases for a separate C test harness.

The file focuses on edge and coverage data for the conversion: signed zero combinations, negative values that should clamp to zero, positive finite values across the 64-bit and 128-bit boundaries, infinities, NaNs, subnormal high/low doubles, and many generated IBM double-double pairs. The opening comment explains the generation strategy: choose high-double mantissas in `[1,2)`, choose low-double exponents below the high-double exponent by more than 52 bits, and vary the signs of high and low parts.

## Important APIs/Data Structures

- `INFINITY` maps to `__builtin_inf()` for explicit infinite inputs.
- `QNAN` maps to `__builtin_nan("")` for quiet-NaN inputs.
- `INIT_U128(HI, LO)` constructs a `__uint128_t` expected result by shifting a 64-bit high half left by 64 bits and OR-ing the low half.
- `struct testCase` stores one conversion case:
  - `double hiInput`: the high component of the IBM double-double value.
  - `double loInput`: the low component of the IBM double-double value.
  - `__uint128_t result128`: the expected unsigned 128-bit conversion result.
- `struct testCase testList[]` is the main fixture array. It contains 1,319 initializer rows.
- `static const int numTests` computes the case count from `sizeof(testList) / sizeof(struct testCase)`.

## Control Flow

There is no executable control flow in this header. Consumers are expected to include it, iterate `testList[0]` through `testList[numTests - 1]`, construct or reinterpret each `{hiInput, loInput}` pair as the target PowerPC IBM double-double `long double`, call `__fixunstfti`, and compare the returned `__uint128_t` against `result128`.

The table layout itself encodes test progression. Early rows cover canonical boundaries and special values; later rows provide generated cases over a wide exponent range, including combinations where the low double shifts integer bits near the low 64-bit half and cases close to the unsigned 128-bit limit.

## Dependencies

This header depends on compiler support for:

- `double` hexadecimal floating constants.
- `__uint128_t`.
- `__builtin_inf()` and `__builtin_nan("")`.
- Consumers that understand IBM double-double `long double` layout and combine `hiInput`/`loInput` correctly.

The header does not include standard headers itself. It assumes the including translation unit provides a compilation environment where `__uint128_t` is recognized.

## Integration Points

The primary integration point is the compiler-rt builtins unit-test suite for PowerPC. A separate `fixunstfti` test source can include this header, use `testList` and `numTests`, and validate the ABI builtin `__fixunstfti`.

The table also integrates with compiler-rt's broader conversion test style: generated fixtures are separated from small harness files, which keeps the executable test logic simple while allowing large architecture-specific input coverage. The `hiInput`/`loInput` split matches the nearby PowerPC double-double helper style, where a `long double` can be inspected or constructed through paired doubles.

## Risks

- The fixture is architecture-specific. On targets where `long double` is not IBM double-double, the `hiInput`/`loInput` interpretation would not describe the runtime representation being tested.
- Expected results for NaN and infinity are implementation-specific for the builtin contract. Any semantic change in compiler-rt's out-of-range or NaN conversion behavior would require coordinated fixture updates.
- Because this is a large literal table, single-row transcription errors are hard to audit manually and may produce narrow, hard-to-diagnose failures.
- The `INIT_U128` macro assumes `HI` and `LO` constants are valid halves of the expected unsigned result. Incorrect literal widths or signedness assumptions in consumers could affect diagnostics or comparisons.
- The header defines common names such as `INFINITY`, `QNAN`, `struct testCase`, `testList`, and `numTests`; including it with another fixture that defines the same symbols would collide.

## Test/Build Signals

- Successful compilation signals support for GNU/Clang extensions used by compiler-rt tests: `__uint128_t`, builtin infinity/NaN constructors, and hexadecimal floating literals.
- Runtime pass/fail is supplied by the including harness, not this header. A correct harness should report no mismatches across all `numTests` entries.
- Boundary rows provide useful failure localization: mismatches near zero, `2^64`, `2^127`, infinities, NaNs, or generated exponent bands can indicate whether the bug is in sign handling, special-value handling, high-half assembly, low-half contribution, or saturation/overflow behavior.
