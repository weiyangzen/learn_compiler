# Research: sources/llvm-project/compiler-rt/test/builtins/Unit/ashrdi3_test.c

## Purpose
This file tests compiler-rt's 64-bit arithmetic right-shift helper `__ashrdi3`, including sign extension for negative values.

## Important APIs/Data Structures
The key declaration is `COMPILER_RT_ABI di_int __ashrdi3(di_int a, int b)`. `test__ashrdi3()` wraps one call and compares it with an expected `di_int`. A compile-time array assertion checks the `di_int` and `si_int` size relationship.

## Control Flow
`main()` first tests positive input across small shifts, 32-bit boundary shifts, and high shifts. It then repeats similar ranges for negative 64-bit patterns, including near-maximum right shifts that should fill with sign bits. Each failure returns immediately.

## Dependencies
The test uses `int_lib.h`, `<stdio.h>`, and requires the runtime feature `librt_has_ashrdi3`.

## Integration Points
The lit `RUN` line builds with `%clang_builtins` and `%librt`. This is an ABI-level test for the helper that compiler code generation may call for signed 64-bit right shifts.

## Risks
It intentionally avoids out-of-range shift counts. The test relies on signed `di_int` constants and expected two's-complement behavior encoded in hexadecimal results.

## Test/Build Signals
A passing run exits `0`. On mismatch, the helper prints the input, shift count, actual result, and expected result before returning failure to `main()`.
