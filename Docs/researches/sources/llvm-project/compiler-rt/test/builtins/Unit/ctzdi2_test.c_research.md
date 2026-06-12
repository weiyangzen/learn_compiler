# Research: sources/llvm-project/compiler-rt/test/builtins/Unit/ctzdi2_test.c

## Purpose
This file tests `__ctzdi2`, compiler-rt's helper for counting trailing zero bits in nonzero 64-bit integers.

## Important APIs/Data Structures
It declares `COMPILER_RT_ABI int __ctzdi2(di_int a)`. `test__ctzdi2()` wraps the call and compares against an expected count. A compile-time assertion checks `di_int` is twice `si_int`.

## Control Flow
`main()` tests low-bit patterns, 32-bit boundary cases, high-half-only values, and the top bit. The zero case is commented out because the helper precondition excludes zero.

## Dependencies
Dependencies are `int_lib.h`, `<stdio.h>`, and lit feature `librt_has_ctzdi2`.

## Integration Points
The test links `%librt` and directly validates the compiler-rt ABI symbol used for 64-bit count-trailing-zero lowering.

## Risks
Undefined zero-input behavior is not covered. The case list is representative and boundary-oriented, not exhaustive over all bit positions.

## Test/Build Signals
Success exits `0`; any mismatch prints the input and expected count before returning `1`.
