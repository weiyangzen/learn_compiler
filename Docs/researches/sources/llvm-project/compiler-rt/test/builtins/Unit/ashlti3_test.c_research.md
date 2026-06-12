# Research: sources/llvm-project/compiler-rt/test/builtins/Unit/ashlti3_test.c

## Purpose
This test verifies compiler-rt's 128-bit left-shift helper `__ashlti3` when the target supports `int128`.

## Important APIs/Data Structures
It declares `COMPILER_RT_ABI ti_int __ashlti3(ti_int a, int b)` inside `CRT_HAS_128BIT`. The test uses `make_ti()` and `twords` from `int_lib.h` to construct and print high/low halves of `ti_int`.

## Control Flow
When 128-bit support is present, `main()` shifts a repeated 128-bit pattern by counts across low-word, word-boundary, and high-word regions: 0 to 4, 28 to 36, 60 to 68, 92 to 100, and 124 to 127. Each case calls `test__ashlti3()`, which compares the runtime result to an expected `make_ti()` value. Without support, the test prints `skipped`.

## Dependencies
The file depends on `int_lib.h`, `<stdio.h>`, `CRT_HAS_128BIT`, and lit requirements `librt_has_ashlti3` plus `int128`.

## Integration Points
It links against `%librt` and directly exercises the compiler-rt ABI symbol for 128-bit left shifts. The skip path lets one source compile in configurations where `ti_int` helpers are unavailable.

## Risks
The test assumes shifts satisfy `0 <= b < bits_in_tword`. Expected constants are hand-written, so maintenance risk is mostly transcription errors around cross-64-bit carry behavior.

## Test/Build Signals
Lit builds and runs the binary. Failures include a full high/low hexadecimal rendering of input, actual output, and expected output; success exits `0`.
