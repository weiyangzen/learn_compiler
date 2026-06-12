# Research: sources/linux/tools/testing/selftests/powerpc/include/gpr_asm.h

## Purpose
Defines assembly helpers for saving and restoring general-purpose register state in PowerPC selftests.

## Important APIs/Data Structures
Provides GPR push/pop-style macros and function entries such as `load_gpr`/`store_gpr`, using stack frame support from `basic_asm.h`.

## Control Flow
Expanded code stores registers to memory, loads test patterns, and restores state around test bodies.

## Dependencies
Depends on `basic_asm.h` and PowerPC general-purpose register ABI conventions.

## Integration Points
Shared by tests that validate signal context, register preservation, and low-level ABI behavior.

## Risks
Register numbering, clobber assumptions, and stack offsets are easy to get wrong and can corrupt the calling frame.

## Test/Build Signals
Successful assembly/link of consumers is the build signal; runtime comparisons of saved GPR state validate behavior.
