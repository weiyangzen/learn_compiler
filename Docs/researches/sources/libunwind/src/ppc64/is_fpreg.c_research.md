# Research: sources/libunwind/src/ppc64/is_fpreg.c

## Purpose
Classifies PPC64 register numbers as floating-point or not so generic code can choose scalar vs FP accessors.

## Important APIs/Data Structures
Only API is `unw_is_fpreg(int regnum)`, implemented as a range check over `UNW_PPC64_F0..UNW_PPC64_F31`.

## Control Flow
Single range check, no side effects.

## Dependencies
Depends on `libunwind_i.h` for PPC64 register constants.

## Integration Points
Used by generic register-copy and resume logic throughout the backend.

## Risks
Risk is stale bounds if the register numbering model changes.

## Test/Build Signals
Validation is indirect through correct routing of PPC64 FP registers in resume and inspection paths.
