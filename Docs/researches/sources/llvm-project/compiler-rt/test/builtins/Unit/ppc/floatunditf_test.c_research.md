# Research: sources/llvm-project/compiler-rt/test/builtins/Unit/ppc/floatunditf_test.c

## Purpose

This file is a compiler-rt builtin unit test for PowerPC64 little-endian targets. It validates `long double __floatunditf(uint64_t)`, the unsigned 64-bit integer to `long double` conversion for the PowerPC IBM double-double format. The test compares the high and low double components produced by the builtin against table-driven expected values.

## Important APIs/Data Structures

- `COMPILER_RT_ABI long double __floatunditf(uint64_t)`: external compiler-rt builtin declaration. `COMPILER_RT_ABI` comes from `int_lib.h` and controls the runtime ABI decoration for the symbol.
- `DD`: double-double inspection type included from `DD.h`. This file uses `DD expected` and `DD computed`, assigning `expected.hi`, `expected.lo`, and reading/writing `computed.ld`, `computed.hi`, and `computed.lo`.
- `tests` and `numTests`: provided by `floatunditf_test.h`. Each row is expected to contain an unsigned input plus `hi` and `lo` expected components.
- `printf`: used to report the first failing input and the expected/computed long-double decompositions.

## Control Flow

The lit directives require `target-is-powerpc64le`, build the test with `%clang_builtins`, link `%librt`, and execute it. `main` declares `DD` containers for expected and computed values, then iterates over all test rows. For each row, it copies the expected high and low double components, calls `__floatunditf(tests[i].input)`, and compares `computed.hi` and `computed.lo` against the expected fields. On the first mismatch, the test prints the failing 64-bit input in hexadecimal, prints expected and computed values with `%La` and `%a`, and returns `1`. If all rows match, it returns `0`.

## Dependencies

The file includes `<stdint.h>` for `uint64_t`, `<stdio.h>` for failure reporting, and `int_lib.h` for `COMPILER_RT_ABI`. It also includes `floatunditf_test.h` for the test vector table and `DD.h` for the IBM double-double view type. Those two included headers are outside this work item's listed source set, so their contents are treated here only through the fields and symbols used by this file. The runtime implementation is supplied externally by `%librt`.

## Integration Points

The test integrates with LLVM lit through the `REQUIRES` and `RUN` comments. It directly targets the compiler-rt ABI symbol `__floatunditf`, making it a runtime builtin regression test rather than a frontend cast test. It shares the same PowerPC double-double testing pattern as related ppc builtin tests: construct expected high/low halves, convert through the builtin, and compare the representation components exactly.

## Risks

The test is specific to PowerPC IBM double-double layout and would not be meaningful on targets where `long double` is binary128, 80-bit extended precision, or an alias for `double`. The exact component comparison can detect representation changes that preserve numeric equality but alter high/low decomposition. The format string prints `tests[i].input` with `%016llx`; this assumes the test table input type is compatible with `unsigned long long` formatting in practice. Since the test stops at the first failure, later table regressions are hidden until earlier failures are fixed.

## Test/Build Signals

The test runs only under `target-is-powerpc64le`. Its lit build line is `%clang_builtins %s %librt -o %t`, followed by `%run %t`. Success is silent with exit code `0`; failure prints the first mismatched conversion and exits `1`. The signal is a focused check that unsigned 64-bit to IBM double-double conversion in compiler-rt preserves the expected high and low double components.
