# Research: sources/linux/arch/s390/lib/tishift.S

## Purpose
This assembly file provides 128-bit shift helper routines used by compiler-generated code on s390: arithmetic left shift, arithmetic right shift, and logical right shift.

## Important APIs/Data Structures
It exports `__ashlti3`, `__ashrti3`, and `__lshrti3`. Each routine loads a 128-bit input from memory, shifts the high/low halves according to the requested count in `%r4`, and stores the result to the output pointer.

## Control Flow
Each helper first handles the zero-shift fast path, then splits behavior into counts below 64 bits and counts of 64 bits or more. Cross-half propagation is handled with temporary registers so the shifted-out bits of one half flow into the other when appropriate.

## Dependencies
It depends on standard s390 linkage/export conventions and speculation-safe return macros from `<asm/nospec-insn.h>`.

## Integration Points
These helpers are part of the default s390 library build and satisfy compiler runtime requirements for 128-bit shift operations that cannot be inlined directly.

## Risks
Compiler helper routines must be exact. Edge cases around shift counts of 0, 63, 64, and larger are the main correctness risk.

## Test/Build Signals
Successful linkage of code using 128-bit shifts is the immediate build signal. Runtime validation is indirect through any kernel or module code that triggers compiler-emitted calls to these helpers.
