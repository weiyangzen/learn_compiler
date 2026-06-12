# Research: sources/llvm-project/compiler-rt/test/builtins/Unit/compiler_rt_fmaxl_test.c

## Purpose
This test compares compiler-rt's quad/long-double `__compiler_rt_fmaxl` helper with libc `fmaxl` when long double is IEEE binary128.

## Important APIs/Data Structures
`QUAD_PRECISION` selects `fp_t` from `fp_lib.h`. The test is active only when `CRT_HAS_TF_MODE` and `CRT_LDBL_IEEE_F128` are defined. It uses `twords` to print 128-bit floating representations as high/low halves.

## Control Flow
On supported configurations, `main()` iterates all pairs in `cases[]` and calls `test__compiler_rt_fmaxl()`. The helper compares compiler-rt and libc results while treating all NaNs as equivalent and `+0`/`-0` as equal. Unsupported configurations print `skipped`.

## Dependencies
Dependencies include `<fenv.h>`, `<math.h>`, `<stdio.h>`, `fp_lib.h`, and libc `fmaxl`.

## Integration Points
The test links `%librt` and checks compiler-rt's binary128 `fmaxl`-style helper against the platform's long-double library only when the formats are compatible.

## Risks
The key risk is format mismatch: comparing compiler-rt IEEE binary128 with non-IEEE or non-128-bit `long double` would be invalid, so the file guards it. NaN payload/sign and zero sign are intentionally not strict.

## Test/Build Signals
Supported success exits `0`; unsupported mode exits `0` after `skipped`. Failures print high/low representations for inputs, compiler-rt result, and libc result.
