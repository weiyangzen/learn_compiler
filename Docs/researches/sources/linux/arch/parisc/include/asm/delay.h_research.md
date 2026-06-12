# Research: sources/linux/arch/parisc/include/asm/delay.h

## Purpose
Declares PARISC busy-wait delay helpers used by generic time-delay APIs.

## Important APIs/Data Structures
Defined inline/local routines: `__delay`, `udelay`.

## Control Flow
Runtime flow lives in the implementation elsewhere; this header exposes the architecture entry points and macros that route `udelay`/`ndelay` style calls.

## Dependencies
Dependencies are intentionally minimal and mostly come from whichever source file includes this header.

## Integration Points
Included by generic delay infrastructure and low-level drivers that require calibrated spinning.

## Risks
Delay calibration errors produce subtle timing failures in early boot and hardware bring-up.

## Test/Build Signals
Signals are successful build linkage to the delay implementation and stable device initialization that depends on short waits.
