# Research: sources/llvm-project/compiler-rt/test/builtins/Unit/ppc/qmul_test.c

## Purpose

This file is a compiler-rt builtins unit test for the PowerPC64 little-endian IBM double-double `long double` multiplication helper `__gcc_qmul`. It checks special-value multiplication behavior and verifies that generated finite test vectors remain within the expected ULP tolerance.

The test is run only for `target-is-powerpc64le` and is compiled through `%clang_builtins` with `%librt`, so it validates the runtime builtin implementation as it is linked into compiler-rt tests.

## Important APIs and Data Structures

- `long double __gcc_qmul(long double x, long double y)`: external helper under test. The file calls it directly to validate PowerPC long double multiplication.
- `DD`: included from `DD.h`; provides access to a `long double` as high and low `double` components and lets the test construct operands from table entries.
- `struct testVector`: stores `xhi`, `xlo`, `yhi`, `ylo`, `rhi`, and `rlo` as doubles, representing two double-double inputs and the expected result.
- `edgeCases[]`: table covering signed zero products, zero times infinity, finite times infinity, infinity times infinity, quiet NaNs, and sign propagation.
- `accuracyTests[]`: generated hexadecimal floating-point vectors for finite products, overflow to infinity, and underflow or signed-zero-sensitive products.
- `numEdgeCases` and `numAccuracyTests`: array-size-derived loop bounds.
- `INFINITY`, `HUGE`, and `QNAN`: local constants used by the special-case table.
- `memcmp`: declared locally and used to compare exact `DD` representations for expected zero results.
- `ilogb`, `scalbn`, and `__builtin_fabs`: used to convert absolute component error into an approximate ULP error for double-double precision.

## Control Flow

`main` first calls `testEdgeCases()` and exits with failure on any exact special-case mismatch. It then calls `testAccuracy()` and fails if the worst measured error exceeds `2.0` ULPs.

`testEdgeCases()` walks every row in `edgeCases[]`, copies the operand and expected fields into `DD` values, computes `DD c = { .ld = __gcc_qmul(a.ld, b.ld) }`, and checks the result:

- If the expected high part is NaN, the computed high part must be NaN and the low part must be `0.0`.
- If the expected high part is zero, `memcmp` compares the complete `DD` object so signed zero is preserved.
- Otherwise both result components must exactly match the expected high and low doubles.

The first mismatch emits a diagnostic using multiplication notation and returns failure.

`testAccuracy()` uses `accuracyTests[]` to evaluate non-special multiplication results. It computes the helper result, calculates `fabs(((r.hi - c.hi) + r.lo) - c.lo)`, and scales that error by `scalbn(error, 106 - exponent)` where `exponent` is based on `ilogb(r.hi)` and clamped to `-1022`. It returns the maximum observed ULP value, initialized to `0.5`. If `PRINT_ACCURACY_INFORMATION` is defined, each new worst case is printed with operands, expected result, computed result, and ULP error.

The commented generator block shows that MPFR was used to create the checked-in vectors at 106-bit precision and that each random pair was expanded into sign variants. That block is documentation for regenerating the table, not active test code.

## Dependencies

- Requires a PowerPC64 little-endian target and the IBM double-double `long double` ABI.
- Depends on compiler-rt lit substitutions `%clang_builtins`, `%librt`, and `%run`.
- Includes `<stdio.h>` for diagnostics and `<math.h>` for `ilogb` and `scalbn`.
- Depends on `DD.h` for ABI-aware `long double` component access.
- Links against the compiler-rt runtime implementation of `__gcc_qmul`.
- The inactive generator comment references MPFR/GMP and math routines, but normal test execution does not require MPFR.

## Integration Points

This file belongs to the PowerPC-specific compiler-rt builtins unit tests. The lit target requirement prevents accidental execution on incompatible platforms. The direct helper declaration makes it an ABI and symbol-level regression test for `__gcc_qmul`, not merely a source-level multiplication test.

`DD.h` is the bridge between the source tables and the runtime ABI. The test depends on the same high/low ordering and `long double` layout used by the helper implementation and the target compiler.

## Risks

- The edge-case table intentionally requires exact behavior for signed zero, infinity, and NaN low components; implementation changes that are numerically plausible but ABI-incompatible will fail.
- NaN validation checks NaN-ness and zero low component, but not a particular NaN payload.
- `memcmp` on `DD` is strict and assumes no unstable padding bytes affect the object representation.
- The ULP metric is tailored to IBM double-double precision and expected-result exponents; it may not capture every possible rounding-quality issue.
- The multiplication tolerance is `2.0` ULPs, so regressions below that bound may remain test-passing.
- Some accuracy vectors expect infinity or signed zero for extreme products, making the test sensitive to overflow and underflow handling as well as ordinary finite rounding.

## Test and Build Signals

- Build/run signal: `// RUN: %clang_builtins %s %librt -o %t && %run %t`.
- Target gate: `// REQUIRES: target-is-powerpc64le`.
- Edge-case failure prints `Error on edge case %a x %a: expected (...), got (...).`
- Accuracy failure is signaled by `testAccuracy() > 2.0`.
- Optional accuracy tracing is controlled by `PRINT_ACCURACY_INFORMATION`.
