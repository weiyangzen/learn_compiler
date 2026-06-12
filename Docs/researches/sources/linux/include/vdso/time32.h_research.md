# Research: sources/linux/include/vdso/time32.h

## Purpose
This header provides 32-bit time constants and type support for compat vDSO builds.

## Important APIs/Data Structures
It defines or imports old 32-bit time-related types and constants used by vDSO time32 entry points.

## Control Flow
There is no direct flow. Compat vDSO implementations use these definitions when filling old `timespec32`-style structures.

## Dependencies
It depends on UAPI time/type definitions from the kernel include environment.

## Integration Points
It integrates with `vdso/gettime.h` prototypes selected for non-64-bit or 32-on-64 vDSO builds.

## Risks
Year-2038-sensitive layouts must remain compatible with old userspace while time64 entry points handle extended ranges.

## Test/Build Signals
Signals include compat vDSO compilation and correct 32-bit `clock_gettime`/`clock_getres` behavior in compat tests.
