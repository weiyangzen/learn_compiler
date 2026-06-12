# Research: sources/linux/arch/parisc/include/asm/grfioctl.h

## Purpose
Exports PARISC graphics ioctl constants and structures for kernel/userspace interfaces tied to the graphics subsystem.

## Important APIs/Data Structures
Important macros/constants: `GRFGATOR`, `S9000_ID_S300`, `GRFBOBCAT`, `GRFCATSEYE`, `S9000_ID_98720`, `GRFRBOX`, `S9000_ID_98550`, `GRFFIREEYE`, `S9000_ID_A1096A`, `GRFHYPERION`.

## Control Flow
Pure ABI header; drivers and user programs interpret the same ioctl numbers and payload layouts.

## Dependencies
Dependencies are intentionally minimal and mostly come from whichever source file includes this header.

## Integration Points
Used by PARISC graphics/framebuffer support and associated userspace tooling.

## Risks
ABI breakage is the central risk because ioctl numbering and struct layout must remain stable.

## Test/Build Signals
Signals are successful driver builds and compatible ioctl handling in existing userspace consumers.
