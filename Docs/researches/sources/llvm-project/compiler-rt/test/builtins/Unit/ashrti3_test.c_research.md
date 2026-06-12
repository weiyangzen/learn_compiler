# Research: sources/llvm-project/compiler-rt/test/builtins/Unit/ashrti3_test.c

## Purpose
This unit test validates compiler-rt's 128-bit arithmetic right-shift helper `__ashrti3`, primarily checking sign propagation across the 64-bit half boundary.

## Important APIs/Data Structures
Inside `CRT_HAS_128BIT`, it declares `COMPILER_RT_ABI ti_int __ashrti3(ti_int a, int b)`. It uses `make_ti()` to build inputs and expected values and `twords` to print high and low halves.

## Control Flow
`main()` runs only when 128-bit support is available. It shifts a negative 128-bit pattern by counts from small values through 64-bit and high-end boundaries. `test__ashrti3()` computes the runtime result, formats diagnostic halves if it differs, and returns a failure flag. Without 128-bit support, the test prints `skipped`.

## Dependencies
Dependencies are `int_lib.h`, `<stdio.h>`, `CRT_HAS_128BIT`, and lit requirements `librt_has_ashrti3` and `int128`.

## Integration Points
The file links with `%librt` and targets the compiler-rt ABI symbol used for signed 128-bit right shifts on platforms needing helper calls.

## Risks
Coverage is boundary-oriented rather than exhaustive. It assumes the input and expected literals encode the desired signed `ti_int` values under compiler-rt's integer typedefs.

## Test/Build Signals
Successful execution exits `0`. Failure prints a high/low hexadecimal trace for the operand, shift count, actual result, and expected result.
