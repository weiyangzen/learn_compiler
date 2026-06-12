# Research: sources/libunwind/src/ppc32/is_fpreg.c

## Purpose
Classifies PPC32 register numbers as floating-point or non-floating-point so generic loops can dispatch to scalar vs FP accessors cheaply.

## Important APIs/Data Structures
Only API is `unw_is_fpreg(int regnum)`. It relies solely on the PPC32 FPR range `UNW_PPC32_F0..UNW_PPC32_F31`.

## Control Flow
Single range check with no side effects or error path.

## Dependencies
Depends on `libunwind_i.h` for register constants.

## Integration Points
Used by generic resume/state-copy logic and any caller that must choose between `access_reg` and `access_fpreg`.

## Risks
Low algorithmic risk but high dependency on correct numbering; stale bounds would route copies through the wrong accessor family.

## Test/Build Signals
Validation is indirect: register-copy and resume paths must correctly recognize PPC32 FPRs at runtime.
