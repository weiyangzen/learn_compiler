# Research: sources/linux/arch/arm64/lib/tishift.S

## Purpose
This file implements 128-bit shift helper routines used when the compiler needs out-of-line support for doubleword shifts on ARM64.

## Important APIs/Data Structures
The exported APIs are `__ashlti3`, `__ashrti3`, and `__lshrti3`. Inputs are the low/high 64-bit halves in `x0/x1` with the shift count in `x2`, and the shifted low/high result is returned in `x0/x1`.

## Control Flow
Each helper first handles zero shifts, then distinguishes counts below 64 from counts of 64 or more. For sub-64 shifts it combines the halves with opposite-direction shifts and ORs; for 64+ shifts it moves data entirely between halves and uses sign extension only for arithmetic right shift.

## Dependencies
It depends only on assembler support and is built as part of [`sources/linux/arch/arm64/lib/Makefile`](/home/sansha-2/Github/learn_compiler/sources/linux/arch/arm64/lib/Makefile).

## Integration Points
These helpers are compiler-runtime glue rather than hand-called kernel APIs. They satisfy generated code that requires `ti`-mode shifts without inlining.

## Risks
The key risks are incorrect behavior at the 64-bit boundary and wrong sign extension in `__ashrti3`. Because these helpers are generic arithmetic building blocks, a bug can surface far from the originating code.

## Test/Build Signals
Signals are successful symbol resolution for compiler-generated references and correct results for shift counts of 0, 1, 63, 64, and larger values.
