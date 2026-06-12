# Research: sources/llvm-project/compiler-rt/test/builtins/Unit/compiler_rt_scalbnl_test.c

## Purpose
This quad/long-double test compares compiler-rt's `__compiler_rt_scalbnl` with libc `scalbnl` for TF-mode configurations.

## Important APIs/Data Structures
`QUAD_PRECISION` selects `fp_t` and representation helpers from `fp_lib.h`. The active block requires `CRT_HAS_TF_MODE` and uses `twords` to print 128-bit input and result representations. `cases[]` includes special values, zeros, finite values, long-double limits, and binary128 subnormal-adjacent constants.

## Control Flow
Supported `main()` calls `iterate_cases("default")`. That routine tests each case with exponents from `-5` to `5`, plus `-100000`, `100000`, `INT_MIN`, and `INT_MAX`. Rounding-mode tests are explicitly skipped because compiler-rt's quad-precision multiply ignores the current rounding mode. Unsupported configurations print `skipped`.

## Dependencies
Dependencies include `fp_lib.h`, `<fenv.h>`, `<float.h>`, `<limits.h>`, `<math.h>`, `<stdio.h>`, and libc `scalbnl`.

## Integration Points
The file links `%librt` and uses libc as the oracle for long-double scaling. z/OS excludes special values with different libc behavior; `CRT_LDBL_IEEE_F128` gates use of `LDBL_TRUE_MIN`.

## Risks
The test prints the case/exponent index inside the normal loop, so successful runs may be noisy. Coverage is platform-dependent for TF mode, z/OS, VE subnormal handling, and IEEE-F128 long-double support.

## Test/Build Signals
Supported success exits `0`; unsupported mode prints `skipped`. Failures print mode, input high/low bits, exponent, compiler-rt result, and libc result.
