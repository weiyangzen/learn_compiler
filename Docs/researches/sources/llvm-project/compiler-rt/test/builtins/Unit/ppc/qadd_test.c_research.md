# Research: sources/llvm-project/compiler-rt/test/builtins/Unit/ppc/qadd_test.c

## Purpose

This file is a compiler-rt builtins unit test for the PowerPC64 little-endian `__gcc_qadd` runtime entry point. It validates IBM double-double `long double` addition by constructing operands and expected results from explicit high/low `double` components, calling `__gcc_qadd`, and checking both special-value behavior and numerical accuracy.

The lit header limits execution to `target-is-powerpc64le` and compiles the file with `%clang_builtins`, links against `%librt`, then runs the produced executable. The test therefore acts as an ABI and correctness signal for the PowerPC double-double implementation rather than as portable host-side C logic.

## Important APIs and Data Structures

- `long double __gcc_qadd(long double x, long double y)` is the builtin under test. The file declares it directly and expects the runtime library link to resolve it.
- `DD` comes from `DD.h`. The test uses it as a representation bridge between IBM double-double `long double` and its two `double` components, assigning `hi` and `lo` fields and reading/writing the `ld` member.
- `struct testVector` stores one complete case as six `double` values: `xhi`, `xlo`, `yhi`, `ylo`, `rhi`, and `rlo`.
- `edgeCases[]` contains manually written special-value cases for signed zero, infinities, finite extremes, and quiet NaNs.
- `accuracyTests[]` is a large table of generated finite cases, including broad exponent-range pairs and overlapping operands.
- `numEdgeCases` and `numAccuracyTests` derive loop bounds with `sizeof(array) / sizeof(struct testVector)`.
- `INFINITY`, `HUGE`, and `QNAN` are local macros for edge-case construction. `HUGE` is the largest finite binary64 literal used as a component; `QNAN` is produced with `__builtin_nan("")`.

## Control Flow

`main` runs the stricter special-case validation first through `testEdgeCases()`. Any nonzero result exits with failure. It then calls `testAccuracy()` and fails if the worst observed error is greater than `1.0` ulp.

`testEdgeCases()` iterates over `edgeCases[]`. For each vector, it loads `a`, `b`, and expected `r` as `DD` values, computes `c` with `DD c = { .ld = __gcc_qadd(a.ld, b.ld) };`, and validates according to the expected result class. Expected NaNs are checked by `r.hi != r.hi`; the computed high component must also be NaN and the low component must be `0.0`. Expected zeros are compared with `memcmp` over the whole `DD`, preserving signed-zero details. Other results compare `hi` and `lo` numerically. On failure, the function prints the case and returns `1`.

The large comment block between the edge-case and accuracy tables records the MPFR-based generator that produced the finite accuracy vectors. The generator uses 106-bit precision, converts MPFR numbers into high and residual low `double` components, and emits sign variations. That generator is documentation only in this test file; it is not compiled.

`testAccuracy()` iterates over `accuracyTests[]`, constructs `DD` operands and expected results, calls `__gcc_qadd`, and computes an absolute residual error as `fabs(((r.hi - c.hi) + r.lo) - c.lo)`. Nonzero error is scaled into a double-double ulp estimate using `ilogb(r.hi)`, clamped at the binary64 minimum normal exponent floor of `-1022`, and `scalbn(error, 106 - exponent)`. The function tracks the maximum ulp error, starting from `0.5`, optionally prints improved worst cases under `PRINT_ACCURACY_INFORMATION`, and returns the worst value.

## Dependencies

- `stdio.h` supplies `printf` diagnostics.
- `DD.h` supplies the PowerPC double-double helper type expected to expose `hi`, `lo`, and `ld`.
- `math.h` supplies `ilogb` and `scalbn`; the file also uses compiler builtins `__builtin_fabs`, `__builtin_inf`, and `__builtin_nan`.
- `memcmp` is declared manually with a `sizeof`-derived third-argument type, avoiding a direct `string.h` include.
- The lit substitutions `%clang_builtins`, `%librt`, and `%run` are required by the compiler-rt test harness.
- The runtime library must provide `__gcc_qadd`; otherwise the link step fails before any runtime validation.

## Integration Points

The test integrates with compiler-rt's builtins test suite through the `// REQUIRES:` and `// RUN:` comments. Its source path under `test/builtins/Unit/ppc/` and the `target-is-powerpc64le` requirement make it part of the PowerPC-specific builtin coverage.

At runtime, the important integration boundary is the ABI representation of `long double` as IBM double-double on PowerPC. The test assumes that the `DD` union or struct in `DD.h` maps a `long double` to the same high/low `double` components that `__gcc_qadd` consumes and returns. It also assumes the linked compiler-rt implementation follows the GCC-compatible `__gcc_qadd` symbol contract.

The accuracy table is tied to the MPFR generation logic preserved in the comment. Future vector updates should preserve the six-field `struct testVector` contract and should regenerate expectations with the same rounding mode and precision assumptions to remain comparable.

## Risks

- The test is highly representation-sensitive. Any change to `DD.h`, PowerPC `long double` layout, endianness handling, or compiler ABI settings can invalidate comparisons even if source-level arithmetic looks correct.
- The edge-case zero checks use `memcmp` over `DD`, intentionally preserving signed-zero bits. That catches ABI-sensitive regressions but can fail if padding or representation details are not stable in `DD`.
- NaN validation is intentionally coarse for payload/sign but strict about `lo == 0.0`. Implementations that produce a valid NaN with a different low component will fail this test.
- The accuracy check uses a custom ulp estimate based on the high component exponent and 106-bit double-double precision. Bugs in expected-vector generation, exponent scaling, or cancellation-sensitive residual calculation could either hide small issues or overstate errors.
- The file is large and table-driven, so accidental edits to a single hexadecimal literal can silently change expected behavior unless the test is rerun on the required target.

## Test and Build Signals

- Build signal: `// RUN: %clang_builtins %s %librt -o %t && %run %t` verifies that the source compiles with the builtins test compiler settings and links against compiler-rt.
- Target gating signal: `// REQUIRES: target-is-powerpc64le` prevents unsupported targets from running a representation-specific test.
- Runtime pass signal: `main` returns `0` only if all edge cases match and `testAccuracy()` reports a worst error no greater than `1.0` ulp.
- Runtime failure signal: edge-case failures print the operand high components plus expected and computed high/low result components. Accuracy failures do not print by default, but defining `PRINT_ACCURACY_INFORMATION` enables worst-error diagnostics.
- External regeneration signal: the embedded MPFR generator documents how to recreate accuracy vectors, but MPFR is not needed to build or run the checked-in test.
