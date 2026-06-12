# Research: sources/llvm-project/compiler-rt/test/builtins/Unit/ppc/floatditf_test.c

## Purpose

This file is a PowerPC64LE compiler-rt unit test for `__floatditf`, the ABI builtin that converts a signed 64-bit integer (`int64_t`) to `long double`. In this directory, `long double` is expected to use the PowerPC IBM double-double representation, so the test compares the high and low `double` components of the produced value rather than only comparing a scalar `long double`.

The Lit directives restrict the test to `target-is-powerpc64le` and compile/run it with `%clang_builtins %s %librt -o %t && %run %t`.

## Important APIs/Data Structures

- `COMPILER_RT_ABI long double __floatditf(int64_t);` declares the builtin under test with the compiler-rt ABI decoration from `int_lib.h`.
- `floatunditf_test.h` supplies the shared table used by this harness: `tests`, each row's `input`, expected `hi`, expected `lo`, and `numTests`.
- `DD.h` supplies the `DD` helper type used to view a `long double` as double-double components:
  - `expected.hi` and `expected.lo` hold the expected pair from the test table.
  - `computed.ld` receives the `long double` returned by `__floatditf`.
  - `computed.hi` and `computed.lo` expose the returned value's high and low double parts.
- Standard headers:
  - `<stdint.h>` provides `int64_t`.
  - `<stdio.h>` provides `printf` for failure diagnostics.

## Control Flow

`main` initializes local `DD expected` and `DD computed` values, then loops over `i = 0` to `i < numTests`.

For each case:

1. Copy `tests[i].hi` and `tests[i].lo` into the expected double-double view.
2. Call `__floatditf(tests[i].input)` and assign the returned `long double` to `computed.ld`.
3. Compare `computed.hi` against `expected.hi` and `computed.lo` against `expected.lo`.
4. On the first mismatch, print the input and both expected/computed values using `%La` and `%a`, then return `1`.
5. If every row matches, return `0`.

The comparison is exact at the component level, so the harness validates the canonical high/low split expected by compiler-rt for this target.

## Dependencies

The test depends on compiler-rt's Lit test substitutions and runtime library linkage:

- `%clang_builtins` to compile the source in the configured builtins test mode.
- `%librt` to link the compiler-rt runtime implementation containing `__floatditf`.
- `%run` to execute the produced binary under the test environment.

The C source depends directly on `int_lib.h`, `floatunditf_test.h`, and `DD.h`. It also assumes a PowerPC64LE target where `long double` is IBM double-double and where the `DD` helper's representation mapping is valid.

## Integration Points

This test integrates with the compiler-rt builtins unit suite as an architecture-gated conversion test. It exercises the runtime implementation of `__floatditf` through the public compiler-rt ABI symbol rather than through compiler-generated conversion code.

It reuses `floatunditf_test.h`, which is notable because the table name suggests unsigned conversion fixtures. The signed test still consumes that table shape and prints `__floatunditf` in its error string, which means the fixture or diagnostic text is shared with closely related unsigned conversion tests.

The `DD` helper connects the scalar ABI result to the PowerPC-specific representation-level assertion, making this test sensitive to both numeric correctness and exact double-double normalization.

## Risks

- The failure message says `Error on __floatunditf` even though the declaration and call are for `__floatditf`; this can mislead triage when this signed conversion test fails.
- Exact `hi`/`lo` comparison is intentionally strict but makes the test sensitive to representation differences, normalization choices, and target ABI assumptions.
- The test is valid only when `target-is-powerpc64le` provides the expected IBM double-double `long double` layout. Running the logic outside that target model would make the `DD` interpretation unreliable.
- Because the harness stops at the first mismatch, a regression affecting many inputs will initially expose only one failing row.
- The `argc` and `argv` parameters are unused; this is harmless but confirms the test is intended to be entirely table-driven.

## Test/Build Signals

- Build success confirms that `int_lib.h`, `floatunditf_test.h`, `DD.h`, the `COMPILER_RT_ABI` macro, and the `__floatditf` runtime symbol are available in the configured compiler-rt test environment.
- Runtime success is exit code `0`, meaning every table row's returned high and low doubles matched the expected components exactly.
- Runtime failure is exit code `1` after printing the triggering input plus expected and computed `long double`/component values. Those diagnostics are the main signal for identifying whether a bug is in signed integer handling, double-double normalization, or runtime symbol linkage.
