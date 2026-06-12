# Research: sources/llvm-project/compiler-rt/test/builtins/Unit/ppc/qsub_test.c

## Purpose

`qsub_test.c` is a PowerPC64LE compiler-rt builtins unit test for `__gcc_qsub`, the IBM double-double `long double` subtraction helper. It verifies that subtracting two double-double operands preserves required special-case behavior and stays within an acceptable accuracy bound over a large table of generated finite inputs.

## Important APIs and Data Structures

- `long double __gcc_qsub(long double x, long double y)` is the external runtime builtin under test.
- `DD` comes from `DD.h` and is used as a view that exposes an IBM double-double `long double` as `hi` and `lo` double components through `.ld`, `.hi`, and `.lo`.
- `struct testVector` stores one test row: input components `xhi`, `xlo`, `yhi`, `ylo` and expected result components `rhi`, `rlo`.
- `edgeCases[]` covers zero signs, infinities, huge finite values, and quiet NaNs.
- `accuracyTests[]` is a large set of hexadecimal floating-point vectors generated from MPFR-backed code embedded in a comment.
- `numEdgeCases` and `numAccuracyTests` derive loop bounds from the static arrays.
- `testEdgeCases()` returns nonzero on the first exact-result mismatch.
- `testAccuracy()` returns the worst observed ULP error, initialized to `0.5`.

## Control Flow

`main()` runs `testEdgeCases()` first and exits with failure if any special-case vector fails. It then runs `testAccuracy()` and fails if the worst error is greater than `1.0` ULP.

`testEdgeCases()` converts each `edgeCases[]` row into `DD` operands and an expected `DD` result, calls `__gcc_qsub(a.ld, b.ld)`, and reinterprets the returned `long double` as a `DD`. NaN expected results are accepted only when the computed high component is NaN and the low component is `0.0`. Expected zero results are compared with `memcmp()` so signed zero encodings are preserved. Other results compare high and low double components directly. On mismatch it prints the input, expected pair, and computed pair.

`testAccuracy()` iterates through `accuracyTests[]`, builds `a` from the stored x components, negates the stored y components into `b`, and calls `__gcc_qsub(a.ld, b.ld)`. Because `b` is negated before the call, this exercises the subtraction helper against rows whose expected value is effectively the generated high-precision addition result. It computes absolute double-double residual error as `fabs(((r.hi - c.hi) + r.lo) - c.lo)`, scales that by a 106-bit precision window using `ilogb()` and `scalbn()`, and tracks the largest ULP value. Optional diagnostics are compiled under `PRINT_ACCURACY_INFORMATION`.

## Dependencies

The file depends on the compiler-rt lit substitutions `%clang_builtins`, `%librt`, and `%run`; it is gated by `REQUIRES: target-is-powerpc64le`. It includes `<stdio.h>` for failure diagnostics, `<math.h>` for `ilogb()` and `scalbn()`, and `DD.h` for the IBM double-double representation. It declares `memcmp()` directly rather than including `<string.h>`. The test data generation comment depends on MPFR and GMP rounding constants, but that generator is not compiled as part of the test.

## Integration Points

The test integrates with LLVM/compiler-rt's builtins test harness and links against the builtins runtime library that provides `__gcc_qsub`. Its result is consumed only through process exit status: `0` for pass, `1` for edge-case failure or excessive accuracy error. The `DD` representation is the bridge between the C test vectors and the platform ABI for `long double` on supported PowerPC64LE targets.

## Risks

The test is highly representation-sensitive: `memcmp()` on zero results intentionally checks signed-zero bits, and direct `hi`/`lo` comparisons assume the `DD` layout matches the target `long double` ABI. NaN checking is less strict than bitwise comparison and only requires a NaN high component with a zero low component. The accuracy calculation depends on the expected high component's exponent and clamps subnormal exponents at `-1022`; changes to the target format, compiler floating-point options, or runtime rounding behavior could change measured ULPs. The large generated vector table is hard to audit manually, so accidental table edits could silently weaken or misdirect coverage.

## Test and Build Signals

The lit header is the main build signal: the file should compile with `%clang_builtins %s %librt -o %t` and run only on PowerPC64LE-capable targets. A passing run produces no output and exits `0`. Failure signals include a printed edge-case mismatch line from `testEdgeCases()` or a nonzero exit after `testAccuracy()` reports a worst error above `1.0` ULP. Defining `PRINT_ACCURACY_INFORMATION` can expose intermediate worst-error diagnostics for accuracy triage.
