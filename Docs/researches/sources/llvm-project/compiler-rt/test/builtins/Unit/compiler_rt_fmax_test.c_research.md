# Research: sources/llvm-project/compiler-rt/test/builtins/Unit/compiler_rt_fmax_test.c

## Purpose
This test compares compiler-rt's double-precision `__compiler_rt_fmax` implementation with libc `fmax`.

## Important APIs/Data Structures
`DOUBLE_PRECISION` selects `fp_t` and representation helpers from `fp_lib.h`. `test__compiler_rt_fmax()` calls `__compiler_rt_fmax` and `fmax`, comparing numeric results while treating all NaN representations as equivalent. `cases[]` contains NaNs, infinities, signed zeros, small integers, subnormals, and nearby decimal values.

## Control Flow
`main()` performs a Cartesian product over all entries in `cases[]`. Each pair is passed to the test helper; the first mismatch prints a detailed representation-level diagnostic and exits `1`.

## Dependencies
Dependencies are `<fenv.h>`, `<math.h>`, `<stdio.h>`, and `fp_lib.h`. It also depends on the target libc's `fmax` behavior as the oracle.

## Integration Points
The lit `RUN` line builds with `%clang_builtins` and links `%librt`. The test integrates compiler-rt's internal floating helper with libc comparison semantics.

## Risks
Because libc is the oracle, platform-specific `fmax` behavior can affect results. The test intentionally treats `+0` and `-0` as equal and ignores NaN sign/payload, so it does not validate those representation details.

## Test/Build Signals
Success exits `0`. Failure prints both inputs, their bit representations, compiler-rt output, and libc output.
