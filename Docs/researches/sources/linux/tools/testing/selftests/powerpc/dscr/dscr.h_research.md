# Research: sources/linux/tools/testing/selftests/powerpc/dscr/dscr.h

## Purpose
Shared helper header for PowerPC DSCR tests, providing SPR accessors, sysfs default access, constants, and synchronization macros.

## Important APIs/Data Structures
Defines `THREADS`, `COUNT`, `DSCR_MAX`, sysfs paths, `rmb/wmb`, `READ_ONCE`, inline `get_dscr/set_dscr`, `get_dscr_usr/set_dscr_usr`, and `get_default_dscr/set_default_dscr` file helpers.

## Control Flow
Inline helpers read/write privileged and problem-state DSCR SPRs. Default helpers read/write `/sys/devices/system/cpu/dscr_default` as hexadecimal values and exit on errors.

## Dependencies
Depends on `reg.h`, `utils.h`, pthread/sched/sysfs headers, and PowerPC DSCR SPR availability.

## Integration Points
Included by every DSCR test to centralize register and sysfs operations.

## Risks
The header defines non-static functions, so each program must include it carefully as a single translation unit. Sysfs writes can affect the whole system during tests.

## Test/Build Signals
Compile-time success confirms SPR and utility APIs are visible. Runtime tests validate these helpers indirectly.
