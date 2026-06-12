# Research: sources/linux/include/vdso/time64.h

## Purpose
This header provides 64-bit time constants for generic vDSO code.

## Important APIs/Data Structures
It defines nanosecond conversion constants such as `MSEC_PER_SEC`, `USEC_PER_SEC`, `NSEC_PER_SEC`, and related scaling values used in time calculations.

## Control Flow
There is no executable flow. vDSO time and jiffies helpers consume the constants for conversion and resolution calculations.

## Dependencies
It has minimal dependencies and is designed for the constrained vDSO include environment.

## Integration Points
It integrates with `vdso/jiffies.h`, ktime helpers, and generic clock conversion code.

## Risks
Conversion constants are fundamental to timekeeping; incorrect values would corrupt all vDSO time results.

## Test/Build Signals
Signals include vDSO build success and clock conversion tests matching syscall time results.
