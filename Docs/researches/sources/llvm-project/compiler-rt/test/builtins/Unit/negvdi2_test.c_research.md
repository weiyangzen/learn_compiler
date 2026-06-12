# Research: sources/llvm-project/compiler-rt/test/builtins/Unit/negvdi2_test.c

## Purpose
This unit test validates `__negvdi2`, the compiler-rt builtin for checked signed 64-bit negation that traps/aborts on overflow. It covers normal boundary products and overflow-sensitive cases.

## Important APIs/Data Structures
- Tested builtin: `__negvdi2`.
- Primary type: `di_int` from `int_lib.h`.
- Helper function(s): `__negvdi2`, `main`, `test__negvdi2`.
- Overflow behavior is the central data contract for this file.

## Control Flow
`main` runs boundary-value negation cases around zero, positive values, negative values, and signed limits. The overflowing minimum-value negation is documented as a commented-out `abort` case; the active test body verifies only non-overflowing inputs so the executable can run normally under lit.

## Dependencies
Includes are `"int_lib.h"`, `<stdio.h>`. The test depends on compiler-rt integer typedefs, `COMPILER_RT_ABI`, and the builtins runtime library supplied by `%librt`.

## Integration Points
The file validates checked arithmetic helper symbols that compiler instrumentation or lowering can emit for signed overflow semantics. It complements the unchecked multiply and negation tests in the same directory.

## Risks
Checked-overflow tests are sensitive to platform abort semantics, but this source leaves the aborting overflow case commented out. That keeps the lit executable portable while reducing active coverage of the trap path.

## Test/Build Signals
- Lit command(s): `%clang_builtins %s %librt -o %t && %run %t`.
- Required feature(s): `librt_has_negvdi2`.
