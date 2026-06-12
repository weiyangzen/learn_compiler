# Research: sources/llvm-project/compiler-rt/test/builtins/Unit/negdi2_test.c

## Purpose
This unit test validates `__negdi2`, the compiler-rt builtin for two's-complement negation of signed 64-bit integers. It focuses on regular negation including zero and large signed values.

## Important APIs/Data Structures
- Tested builtin: `__negdi2`.
- Primary type: `di_int` from `int_lib.h`.
- `test___negdi2` compares the returned value with an explicit expected value and prints signed/hex-style diagnostics from the source.
- Helper function(s): `__negdi2`, `main`, `test__negdi2`.

## Control Flow
`main` runs a small sequence of negation checks and returns immediately on the first failure. Successful completion returns `0`.

## Dependencies
Includes are `"int_lib.h"`, `<stdio.h>`. The test uses compiler-rt integer typedefs and links against `%librt`.

## Integration Points
This file validates the arithmetic negation runtime entry point used by compiler lowering on targets that require helper calls for the relevant width.

## Risks
Signed minimum negation has overflow semantics in normal C, so the test is meaningful only insofar as it calls the compiler-rt builtin directly and compares to explicit ABI expectations. 128-bit coverage depends on target support.

## Test/Build Signals
- Lit command(s): `%clang_builtins %s %librt -o %t && %run %t`.
- Required feature(s): `librt_has_negdi2`.
