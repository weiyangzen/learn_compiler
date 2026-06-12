# Research: sources/llvm-project/compiler-rt/test/builtins/Unit/compiler_rt_logb_test.c

## Purpose
This double-precision test compares `__compiler_rt_logb` with libc `logb` over special values and representation-walking cases.

## Important APIs/Data Structures
`DOUBLE_PRECISION` selects `fp_t`, `rep_t`, `signBit`, `fromRep()`, `toRep()`, and `crt_isnan()` from `fp_lib.h`. `cases[]` contains representative finite values, zeros, infinities, and NaNs.

## Control Flow
`main()` runs only for glibc 2.23 or newer according to `__GLIBC_PREREQ`; otherwise it prints `skipped`. Active runs test the fixed cases, then walk a single set bit and a cluster of high bits through the floating representation, checking both positive and sign-toggled values.

## Dependencies
Dependencies are `<math.h>`, `<stdio.h>`, `fp_lib.h`, libc `logb`, and platform `fpclassify`. VE targets skip subnormal cases inside the helper.

## Integration Points
The test links compiler-rt through `%librt` and uses libc as the behavioral oracle. The glibc version gate documents integration sensitivity to older libc `logb` behavior.

## Risks
Skipping on older non-glibc-like environments may reduce coverage. NaN payload/sign differences are ignored. VE subnormal skips mean denormal coverage is target-dependent.

## Test/Build Signals
Success exits `0`; old glibc configurations print `skipped`. Failures print input, representation, compiler-rt result, and libc result.
