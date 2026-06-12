# Research: sources/libunwind/src/ppc64/regname.c

## Purpose
Maps PPC64 register numbers to readable names for diagnostics. Coverage includes scalar, FP, vector, CR, and ABI-specific special registers.

## Important APIs/Data Structures
Key data structure is the static `regname[]` table; exported API is `unw_regname(unw_regnum_t reg)`.

## Control Flow
Simple bounds check then table lookup or `"???"` fallback.

## Dependencies
Depends on `unwind_i.h` and its register constants.

## Integration Points
Used by debug logging in step/resume/accessor code and by any caller that stringifies PPC64 registers.

## Risks
Risk is stale or incomplete naming coverage across the many PPC64 register classes.

## Test/Build Signals
Best signal is accurate register names in PPC64 debug output and tooling.
