# Research: sources/linux/arch/parisc/include/asm/runway.h

## Purpose
Declares simple Runway bus register offsets/constants used by PARISC platform code.

## Important APIs/Data Structures
Important macros/constants: `ASM_PARISC_RUNWAY_H`, `RUNWAY_STATUS`, `RUNWAY_DEBUG`.

## Control Flow
Static constants only; runtime code uses them when touching Runway bus status/debug registers.

## Dependencies
Dependencies are intentionally minimal and mostly come from whichever source file includes this header.

## Integration Points
Included by platform and bus-management code for systems that expose the Runway interconnect.

## Risks
Limited surface but hardware-specific; wrong constants break low-level platform diagnostics and bus management.

## Test/Build Signals
Signals are successful build and correct low-level platform probing on Runway-based systems.
