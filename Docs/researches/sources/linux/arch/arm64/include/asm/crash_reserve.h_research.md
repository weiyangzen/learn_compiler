# Research: sources/linux/arch/arm64/include/asm/crash_reserve.h

## Purpose
Defines arm64 crashkernel reservation alignment and low/high physical address bounds.

## Important APIs/Data Structures
- Important macros/constants: `_ARM64_CRASH_RESERVE_H`, `CRASH_ALIGN`, `CRASH_ADDR_LOW_MAX`, `CRASH_ADDR_HIGH_MAX`.

## Control Flow
Pure constant definitions; reservation code consumes the values during crashkernel placement.

## Dependencies
- Direct header dependencies are minimal; most value is in local constants or declarations.

## Integration Points
Relevant to kdump reservation logic and anything that needs arm64-specific placement limits.

## Risks
Incorrect bounds or alignment can make crash kernels unbootable exactly when post-mortem debugging is needed.

## Test/Build Signals
This is a header-only contract, so the main build signal is successful inclusion and use by arm64 translation units rather than a standalone test target.
