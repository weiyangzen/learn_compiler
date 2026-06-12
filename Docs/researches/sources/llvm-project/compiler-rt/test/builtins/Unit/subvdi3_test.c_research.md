# Research: sources/llvm-project/compiler-rt/test/builtins/Unit/subvdi3_test.c

## Purpose
This file tests the signed 64-bit checked subtraction builtin `__subvdi3`. The builtin returns `a - b` when no signed overflow occurs and is expected to abort on overflow. This unit test exercises only non-overflowing boundary cases.

## Important APIs/Data Structures
The tested API is `COMPILER_RT_ABI di_int __subvdi3(di_int a, di_int b)`, with `di_int` coming from `int_lib.h`. The helper `test__subvdi3(di_int a, di_int b)` compares the builtin result to the C expression `a - b` and reports mismatches using 64-bit formatting.

## Control Flow
`main` contains commented-out calls documenting overflow cases that should abort, but they are not executed. The active tests cover values around signed minimum, signed maximum, zero, and negative operands while avoiding overflow. Each helper failure causes immediate process failure through a nonzero return.

## Dependencies
The file includes `int_lib.h`, `<stdio.h>`, and `<stdlib.h>`. It relies on `%librt` for the `__subvdi3` implementation and on the lit feature `librt_has_subvdi3`.

## Integration Points
This test is part of the compiler-rt builtins suite and is invoked by lit with `%clang_builtins %s %librt -o %t && %run %t`. It complements other checked arithmetic tests by confirming normal return behavior near overflow edges, while abort behavior is only documented in comments here.

## Risks
The helper computes `expected = a - b`; the active cases are chosen to avoid signed overflow, but adding cases without that discipline would introduce undefined behavior in the test itself. The diagnostic string names `test__subvsi3`, a copy-paste issue that could confuse triage but does not affect pass/fail behavior.

## Test/Build Signals
A passing run exits `0`. A mismatch prints the operands, actual value, and expected value, then the process returns `1`. Abort-on-overflow semantics are not automatically verified by the active code.
