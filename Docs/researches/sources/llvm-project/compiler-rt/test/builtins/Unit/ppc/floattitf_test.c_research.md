# Research: sources/llvm-project/compiler-rt/test/builtins/Unit/ppc/floattitf_test.c

## Purpose

This file is a compiler-rt builtin unit test for PowerPC64 little-endian targets. It validates `long double __floattitf(__int128_t)`, the signed 128-bit integer to `long double` conversion for the PowerPC IBM double-double `long double` format. The test converts each table entry from `floattitf_test.h`, then compares the high and low `double` components of the resulting IBM double-double value against the expected components.

## Important APIs/Data Structures

- `long double __floattitf(__int128_t)`: external builtin under test. The file declares it directly and expects the runtime library linked by `%librt` to provide the implementation.
- `ldUnion`: local union used to view the same `long double` storage as two `double` values or two 64-bit integer words. The test uses the `double d[2]` view for exact high/low component comparison.
- `tests` and `numTests`: provided by the included `floattitf_test.h`. Each entry supplies a signed 128-bit input plus expected `hi` and `lo` doubles.
- Standard C APIs: `printf` is used only on failure to print the input and expected/computed values.

## Control Flow

The lit directives restrict execution to `target-is-powerpc64le` and compile the source with `%clang_builtins`, linking `%librt`, then run the produced executable. `main` initializes local `ldUnion` objects for expected and computed values and loops from `0` to `numTests - 1`. For each case, it copies `tests[i].hi` and `tests[i].lo` into the expected union, converts `tests[i].input128` through `__floattitf`, and stores the result in the computed union. A direct comparison of `computedLongDouble.d[0]`/`d[1]` against `expectedLongDouble.d[0]`/`d[1]` decides pass or fail. On mismatch, the test prints the 128-bit input as two 64-bit hexadecimal halves plus `%La` and `%a` diagnostics for expected and computed values, then returns `1`. If every row matches exactly, it returns `0`.

## Dependencies

The source depends on `<stdint.h>` for `__int128_t`-adjacent integer types and `<stdio.h>` for diagnostics. Its in-scope project dependency is `floattitf_test.h`, which supplies the test table and `numTests`. The builtin implementation is resolved from compiler-rt via `%librt`; this file does not include or inspect the implementation. Correct behavior also depends on the target ABI representing `long double` as IBM double-double with the high component at `d[0]` and low component at `d[1]`.

## Integration Points

This test integrates with LLVM lit through its `REQUIRES` and `RUN` comments. It exercises the PowerPC-specific compiler-rt builtin implementation by name rather than relying on source-level casts, making it a direct ABI/runtime test. The table in `floattitf_test.h` is tightly coupled to this harness: field names, order, and the expected high/low component semantics must remain aligned.

## Risks

The union-based inspection assumes the platform layout of IBM double-double `long double`, including component order. That assumption is guarded by the PowerPC64LE requirement but would be unsafe on other `long double` formats. The test compares `double` components exactly, so any intentional change in normalization, signed zero handling, or low-part representation could fail even if the numeric `long double` value compares equal. Failure diagnostics cast shifted `__int128_t` halves through `long long`, which is adequate for printing bit patterns here but can be visually confusing for negative inputs because the source input is signed.

## Test/Build Signals

The test is enabled only when lit reports `target-is-powerpc64le`. The build command is `%clang_builtins %s %librt -o %t`, followed by `%run %t`. A passing run exits `0` with no output; the first mismatch exits `1` after printing detailed expected/computed IBM double-double components. This makes the file a focused regression signal for signed 128-bit to IBM double-double conversion in compiler-rt.
