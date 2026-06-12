# Research: sources/llvm-project/compiler-rt/test/builtins/Unit/lshrti3_test.c

## Purpose
This unit test validates `__lshrti3`, the compiler-rt builtin for logical right shift of a 128-bit value. It checks 128-bit high/low-word shifts and counts crossing 64-bit boundaries using direct expected integer results.

## Important APIs/Data Structures
- Tested builtin: `__lshrti3`.
- Primary type: `tu_int` from `int_lib.h`.
- `test___lshrti3` calls the builtin, compares against an expected value, and prints a diagnostic on mismatch.
- Helper function(s): `__lshrti3`, `main`, `test__lshrti3`.

## Control Flow
`main` is a linear list of test cases. Each case returns `1` immediately on failure, otherwise execution reaches the final `return 0`. The active test body is guarded by `CRT_HAS_128BIT`.

## Dependencies
Includes are `"int_lib.h"`, `<stdio.h>`. The source depends on compiler-rt integer typedefs and `COMPILER_RT_ABI` declarations from `int_lib.h`, and links the runtime archive through `%librt`.

## Integration Points
The file exercises a single low-level builtin symbol that compiler-generated code may call when the target lacks a native operation or needs a stable runtime ABI. It fits into the builtins Unit suite as a focused executable test.

## Risks
The test avoids undefined C operations in the oracle by using expected constants, but cases must still avoid invalid operations such as division by zero or overshifting. 128-bit variants depend on `CRT_HAS_128BIT`, so unsupported hosts compile but do not exercise the implementation.

## Test/Build Signals
- Lit command(s): `%clang_builtins %s %librt -o %t && %run %t`.
- Required feature(s): `librt_has_lshrti3`, `int128`.
- Compile-time guards include `CRT_HAS_128BIT`, `CRT_HAS_128BIT`.
