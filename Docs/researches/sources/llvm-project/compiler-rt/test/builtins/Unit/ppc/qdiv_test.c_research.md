# Research: sources/llvm-project/compiler-rt/test/builtins/Unit/ppc/qdiv_test.c

## Purpose

This file is a compiler-rt builtins unit test for the PowerPC64 little-endian IBM double-double `long double` division helper `__gcc_qdiv`. It verifies that the runtime helper returns the expected high and low `double` components for special IEEE-style operands and that representative finite divisions stay within an allowed ULP error bound.

The lit annotations scope the test to `target-is-powerpc64le` and build it with `%clang_builtins %s %librt -o %t && %run %t`, so the test exercises the compiler-rt builtin implementation linked from the runtime library rather than only the compiler frontend.

## Important APIs and Data Structures

- `long double __gcc_qdiv(long double x, long double y)`: external builtin under test. The test calls it directly with `long double` operands assembled from double-double components.
- `DD`: included from `DD.h`; used as a representation bridge between a `long double` value (`.ld`) and its high/low double parts (`.hi`, `.lo`). The file assumes this layout matches the target ABI.
- `struct testVector`: six `double` fields: `xhi`, `xlo`, `yhi`, `ylo`, `rhi`, and `rlo`. Each vector describes two double-double operands and the expected double-double result.
- `edgeCases[]`: table of zero, signed zero, infinity, huge finite, and quiet NaN division cases. These entries validate special-value propagation, result signs, zero sign preservation, and NaN handling.
- `accuracyTests[]`: generated finite and overflow-sensitive vectors with expected results, stored as hexadecimal floating literals for exact reproducibility.
- `numEdgeCases` and `numAccuracyTests`: compile-time counts derived from array sizes.
- `INFINITY`, `HUGE`, and `QNAN`: local macros using builtins or exact literals to populate the vectors.
- `memcmp`: declared locally and used only when exact object representation matters for zero results.
- `ilogb`, `scalbn`, and `__builtin_fabs`: used in the accuracy loop to turn absolute error into a double-double-scale ULP estimate.

## Control Flow

`main` runs two phases. First, `testEdgeCases()` must return zero. Second, `testAccuracy()` must return a worst observed error no greater than `4.0`; otherwise `main` exits with failure.

`testEdgeCases()` iterates through `edgeCases[]`, copies each row into `DD a`, `DD b`, and expected `DD r`, computes `DD c = { .ld = __gcc_qdiv(a.ld, b.ld) }`, then compares the result with special handling:

- When the expected high part is NaN, the computed high part must also be NaN and the low part must be `0.0`.
- When the expected high part is zero, `memcmp(&c, &r, sizeof(DD))` checks exact bits, preserving signed-zero distinctions.
- For nonzero non-NaN results, both `hi` and `lo` must compare equal to the expected double components.

On the first mismatch it prints a diagnostic containing the high components of the operands and the expected and computed pairs, then returns failure.

`testAccuracy()` iterates through `accuracyTests[]`, computes `__gcc_qdiv(a.ld, b.ld)`, and measures `error = fabs(((r.hi - c.hi) + r.lo) - c.lo)`. Nonzero error is scaled by `scalbn(error, 106 - exponent)`, where `exponent` is `ilogb(r.hi)` clamped to at least `-1022`, giving an approximate ULP error for a 106-bit IBM double-double result. The maximum observed value is returned, starting from `0.5`. Optional diagnostics are compiled under `PRINT_ACCURACY_INFORMATION`.

The large comment block documents how the accuracy vectors were generated with MPFR at 106-bit precision. It is not part of the active test binary, but it explains the source of the expected results and the sign-variant generation pattern.

## Dependencies

- Requires a PowerPC64 little-endian target where `long double` uses the IBM double-double format expected by `DD.h`.
- Depends on compiler-rt's test harness substitutions `%clang_builtins`, `%librt`, and `%run`.
- Includes `<stdio.h>` for failure diagnostics and `<math.h>` for `ilogb` and `scalbn`.
- Depends on `DD.h` from the same test area to reinterpret `long double` values as high/low double components.
- Links against the runtime library that provides `__gcc_qdiv`.
- The commented generator depends on MPFR/GMP, but those packages are not needed to run this checked-in test.

## Integration Points

This test integrates with LLVM's lit-based compiler-rt builtins tests. The `REQUIRES: target-is-powerpc64le` line prevents it from running on targets where the ABI or helper symbol would not match. The direct declaration of `__gcc_qdiv` means the test is coupled to the runtime symbol name used for PowerPC long double division compatibility.

The `DD` conversion is the key ABI integration point: the expected data is expressed as two doubles, but the helper accepts and returns `long double`. Any ABI change to `long double`, `DD.h`, endianness assumptions, or the helper's symbol contract would affect this test.

## Risks

- Exact `memcmp` for zero results is intentionally strict; it will catch signed-zero regressions but is sensitive to any padding or layout change in `DD`.
- NaN checking only requires `c.hi` to be NaN and `c.lo` to be zero. It does not enforce a specific NaN payload.
- The ULP calculation is based on the expected high component and clamps subnormal exponents; it is appropriate for this regression test but is not a full formal proof of correct rounding.
- Accuracy vectors are generated offline. If the helper semantics, target ABI, or MPFR generation assumptions differ, the table may need regeneration rather than local edits to a few literals.
- The accepted division threshold is `4.0` ULPs, so smaller numerical changes can pass if they stay under that limit.

## Test and Build Signals

- Build/run signal: `// RUN: %clang_builtins %s %librt -o %t && %run %t`.
- Target gate: `// REQUIRES: target-is-powerpc64le`.
- Edge-case failure prints `Error on edge case %a / %a: expected (...), got (...).`
- Accuracy failure is signaled by `testAccuracy() > 4.0`.
- Optional accuracy tracing is available by compiling with `PRINT_ACCURACY_INFORMATION`, which prints each new worst rounding error.
