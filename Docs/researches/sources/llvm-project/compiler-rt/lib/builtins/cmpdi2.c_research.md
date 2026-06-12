# Research: sources/llvm-project/compiler-rt/lib/builtins/cmpdi2.c

## Purpose
Implements signed 64-bit comparison for compiler-generated calls to `__cmpdi2`. It also provides `__aeabi_lcmp` for ARM EABI.

## Important APIs/Data Structures
Exports `__cmpdi2` with `COMPILER_RT_ABI`. The return convention is libgcc-style: `0` for less than, `1` for equal, and `2` for greater than. The implementation uses signed integer typedefs and high/low word views from `int_lib.h`.

## Control Flow
The code compares operands as signed values. For wide types it first evaluates the signed high part to decide ordering; if high parts match, it compares the unsigned low part to distinguish equality from greater/less.

## Dependencies
Depends on `int_lib.h`. The ARM EABI alias/wrapper path is conditionally compiled in the 64-bit variant.

## Integration Points
Integrated wherever generated code lowers a wide signed compare into `__cmpdi2` rather than inline branches. The return encoding is consumed by compiler-generated comparison sequences.

## Risks
The unusual 0/1/2 result encoding is easy to confuse with `strcmp`-style negative/zero/positive. Signed high-word comparison must be preserved, while low-word comparison should remain unsigned.

## Test/Build Signals
Build tests should check symbol export and any ARM EABI alias. Runtime tests should cover equal values, sign boundary values, negative versus positive, and low-word-only differences.
