# Research: sources/llvm-project/compiler-rt/test/builtins/Unit/popcountdi2_test.c

## Purpose
This unit test validates `__popcountdi2`, the compiler-rt builtin for population count of a 64-bit integer. It checks sparse, dense, alternating, and sign-bit-heavy patterns.

## Important APIs/Data Structures
- Tested builtin: `__popcountdi2`.
- Primary type: `di_int` from `int_lib.h`.
- `test___popcountdi2` computes the builtin result and compares it to an expected count/parity value.
- Helper function(s): `__popcountdi2`, `main`, `naive_popcount`, `test__popcountdi2`.

## Control Flow
`main` executes a linear suite of bit-pattern checks and returns nonzero on the first mismatch. For 128-bit tests, values are assembled through the compiler-rt integer helper types and only run when the target supports them.

## Dependencies
Includes are `"int_lib.h"`, `<stdio.h>`, `<stdlib.h>`. The file uses `int_lib.h` typedefs plus standard I/O for failure diagnostics.

## Integration Points
These tests cover bit-manipulation builtins commonly emitted by compilers for parity and population-count operations when no direct instruction is available or when ABI helper calls are required.

## Risks
The expected values are simple but width-sensitive; sign extension or using the wrong typedef width would invalidate the oracle. 128-bit variants are skipped at compile time on targets without `CRT_HAS_128BIT`.

## Test/Build Signals
- Lit command(s): `%clang_builtins %s %librt -o %t && %run %t`.
- Required feature(s): `librt_has_popcountdi2`.
