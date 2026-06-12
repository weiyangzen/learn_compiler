# Research: sources/llvm-project/compiler-rt/test/builtins/Unit/ashldi3_test.c

## Purpose
This unit test validates compiler-rt's 64-bit arithmetic left-shift helper `__ashldi3`.

## Important APIs/Data Structures
The test declares `COMPILER_RT_ABI di_int __ashldi3(di_int a, int b)`. It uses integer typedefs from `int_lib.h`, a helper `test__ashldi3()`, and a compile-time array assertion that `di_int` is twice the size of `si_int`.

## Control Flow
`main()` calls `test__ashldi3()` with a fixed 64-bit pattern and shift counts around important boundaries: 0 to 4, 28 to 36, and 60 to 63. The helper invokes `__ashldi3`, compares the result with a literal expected value, prints an error if needed, and returns a boolean failure flag.

## Dependencies
Dependencies are `int_lib.h`, `<stdio.h>`, and the runtime symbol gated by `librt_has_ashldi3`.

## Integration Points
Lit compiles the file with `%clang_builtins` and links `%librt`. The direct declaration checks the actual runtime entry point used for compiler-generated wide left shifts on targets without native support.

## Risks
The test assumes the documented precondition `0 <= b < bits_in_dword`; it does not exercise undefined or out-of-range shifts. Coverage is value-pattern based rather than exhaustive, so it focuses on carry between 32-bit halves and high-bit truncation.

## Test/Build Signals
The `RUN` line builds and executes the test. Any mismatch prints the input, shift count, actual result, and expected result, then `main()` exits `1`; otherwise it exits `0`.
