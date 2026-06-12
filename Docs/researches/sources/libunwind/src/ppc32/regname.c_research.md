# Research: sources/libunwind/src/ppc32/regname.c

## Purpose
Maps PPC32 register numbers to readable names for diagnostics and debug traces. It improves observability rather than unwind mechanics.

## Important APIs/Data Structures
Main data structure is the static `regname[]` table covering GPRs, control registers, `FPSCR`, and FPRs. Exported API is `unw_regname(unw_regnum_t reg)`.

## Control Flow
Checks whether `reg` is within `ARRAY_SIZE(regname)` and returns the indexed string or `"???"`.

## Dependencies
Depends on `unwind_i.h` for register constants and `ARRAY_SIZE`.

## Integration Points
Consumed by debug logging in step/resume/register-access paths and by external callers that stringify registers.

## Risks
Risk is stale coverage: added register constants degrade to `"???"` or, if numbering changes, misleading names.

## Test/Build Signals
Best signal is correct human-readable register names in PPC32 debug output.
