# Research: sources/llvm-project/compiler-rt/test/builtins/Unit/compiler_rt_logbf_test.c

## Purpose
This single-precision test compares compiler-rt's `__compiler_rt_logbf` against libc `logbf`.

## Important APIs/Data Structures
`SINGLE_PRECISION` selects `fp_t`, `rep_t`, `signBit`, `fromRep()`, and `toRep()` from `fp_lib.h`. The file also includes `int_math.h`. `cases[]` stores representative finite values, zeros, infinities, and NaNs.

## Control Flow
`main()` tests each fixed case, then iterates bit patterns by shifting a single set bit and a three-bit cluster through the representation. For each representation it tests both the raw value and the sign-toggled value. `test__compiler_rt_logbf()` skips subnormals on VE targets and otherwise compares with libc.

## Dependencies
Dependencies are `fp_lib.h`, `int_math.h`, `<math.h>`, `<stdio.h>`, and libc `logbf`.

## Integration Points
The lit build links `%librt`; the test directly compares the compiler-rt helper to the platform math library's single-precision result.

## Risks
The libc oracle can differ on unusual platforms. NaN representations are intentionally considered equivalent. VE subnormal skipping creates target-specific coverage gaps.

## Test/Build Signals
Any mismatch prints hexadecimal representations for input, compiler-rt output, and libc output, then exits `1`. Full pass exits `0`.
