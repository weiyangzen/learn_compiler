# Research: sources/linux/include/vdso/limits.h

## Purpose
This header provides basic integer min/max constants for vDSO code without including standard C library headers.

## Important APIs/Data Structures
It defines signed and unsigned limits for short, int, long, long long, and `UINTPTR_MAX`.

## Control Flow
There is no runtime flow; these are compile-time constants.

## Dependencies
It has no external includes and relies on C integer type widths for the target ABI.

## Integration Points
It supports vDSO helpers such as clocksource definitions that need sentinel or range constants in a freestanding build context.

## Risks
Constants must match compiler ABI widths. vDSO code cannot assume libc `<limits.h>` is available.

## Test/Build Signals
Signals include successful vDSO compilation and no integer-limit mismatches in architecture builds.
