# Research: sources/llvm-project/compiler-rt/test/builtins/Unit/compiler_rt_logbl_test.c

## Purpose
This quad/long-double test compares `__compiler_rt_logbl` with libc `logbl` when compiler-rt has TF-mode support.

## Important APIs/Data Structures
`QUAD_PRECISION` selects the floating representation helpers from `fp_lib.h`; `int_lib.h` provides `twords` for printing 128-bit representations. The active test is gated by `CRT_HAS_TF_MODE`.

## Control Flow
Supported runs test a fixed `cases[]` list, with z/OS excluding values whose `logbl()` behavior differs from the C++ standard. If `CRT_LDBL_IEEE_F128` is defined, it also walks single-bit and three-bit-cluster representations through positive and sign-toggled values. Unsupported configurations print `skipped`.

## Dependencies
The test depends on `fp_lib.h`, `int_lib.h`, `<math.h>`, `<stdio.h>`, libc `logbl`, and platform macros such as `__MVS__`, `__ve__`, and `CRT_LDBL_IEEE_F128`.

## Integration Points
It links against `%librt` and uses libc as a comparison oracle only where long double representation compatibility is considered adequate for the active portions.

## Risks
The file contains progress `printf("l1: %d\n", i++)` lines during bit-walking, which can make passing output noisy. Coverage changes by platform: z/OS, VE, non-TF, and non-IEEE-F128 long double configurations all skip parts.

## Test/Build Signals
Supported success exits `0`; unsupported mode prints `skipped`. Failures print high/low representations for input and both results.
