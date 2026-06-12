# Research: sources/linux/include/vdso/gettime.h

## Purpose
This header declares generic vDSO time-related entry points exported to userspace.

## Important APIs/Data Structures
It forward-declares kernel/user time structures and declares `__vdso_clock_getres`, `__vdso_clock_gettime`, `__vdso_time`, `__vdso_gettimeofday`, `__vdso_clock_gettime64`, and `__vdso_clock_getres_time64`. The prototypes vary for 32-bit/compat builds.

## Control Flow
Libc or userspace calls vDSO symbols first; the implementation reads VVAR data for fast clocks or falls back to syscalls for unsupported cases.

## Dependencies
It includes `<linux/types.h>` and depends on configuration macros `CONFIG_64BIT` and `BUILD_VDSO32_64` for ABI-specific prototypes.

## Integration Points
It integrates with generic/architecture vDSO implementations, symbol versioning, libc clock/time wrappers, and compat time32/time64 ABIs.

## Risks
Prototype mismatch breaks userspace symbol ABI. Compat builds must route old `timespec32` and time64 variants correctly.

## Test/Build Signals
Signals include successful vDSO link/export, libc resolving expected symbols, and clock/time tests passing on native and compat binaries.
