# Research: sources/libunwind/src/riscv/is_fpreg.c

## Purpose
Classifies RISC-V register numbers as floating-point or not so generic code can choose scalar vs FP accessors.

## Important APIs/Data Structures
Only API is `unw_is_fpreg(int regnum)`, implemented as a range check over `UNW_RISCV_F0..UNW_RISCV_F31`.

## Control Flow
Single range check with no side effects.

## Dependencies
Depends on `libunwind_i.h` for register constants.

## Integration Points
Used by generic register-copy and resume logic.

## Risks
Risk is stale bounds if modeled register numbering changes.

## Test/Build Signals
Runtime signal is correct routing of RISC-V FP registers through FP accessors.
