# Research: sources/linux/include/vdso/auxclock.h

## Purpose
This header anchors auxiliary vDSO clock definitions by including public time and type UAPI headers for generic vDSO clock code.

## Important APIs/Data Structures
The file itself defines no structs or constants; it provides the guarded include point `_VDSO_AUXCLOCK_H` and imports Linux time/type UAPI definitions.

## Control Flow
There is no executable flow. It participates in compile-time inclusion for vDSO auxiliary clock consumers.

## Dependencies
It includes `<uapi/linux/time.h>` and `<uapi/linux/types.h>`.

## Integration Points
It integrates with `vdso/datapage.h`, which reserves `aux_clock_data[MAX_AUX_CLOCKS]` for auxiliary clock sources on architectures/configurations that support them.

## Risks
Because this is a minimal wrapper, missing architecture definitions for auxiliary clock counts or IDs would surface in consumers rather than here.

## Test/Build Signals
Build signals are successful generic vDSO compilation on configurations with and without auxiliary clock support.
