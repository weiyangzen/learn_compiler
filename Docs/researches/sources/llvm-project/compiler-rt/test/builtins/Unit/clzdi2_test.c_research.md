# Research: sources/llvm-project/compiler-rt/test/builtins/Unit/clzdi2_test.c

## Purpose
This test validates `__clzdi2`, the compiler-rt helper that counts leading zero bits in a nonzero 64-bit integer.

## Important APIs/Data Structures
It declares `COMPILER_RT_ABI int __clzdi2(di_int a)`. `test__clzdi2()` invokes the helper and compares the returned count to an expected integer. `N` is computed from `sizeof(di_int) * CHAR_BIT`.

## Control Flow
`main()` runs selected nonzero values spanning low bits, upper 32-bit transitions, and high-bit cases. The zero-input test is present only as a commented-out undefined case. Each mismatch prints a diagnostic and causes exit `1`.

## Dependencies
The file depends on `int_lib.h` for integer typedefs, `CHAR_BIT`, and `COMPILER_RT_ABI`, plus `<stdio.h>` for diagnostics. Lit requires `librt_has_clzdi2`.

## Integration Points
The runtime symbol is linked from `%librt`, making this a direct compiler-rt helper test for code generation paths that need 64-bit leading-zero count.

## Risks
The test intentionally excludes `a == 0`, so implementations' undefined-zero behavior is not covered. Cases are representative rather than exhaustive.

## Test/Build Signals
The lit command builds and runs the test. Success exits `0`; failure prints the input and mismatched count.
