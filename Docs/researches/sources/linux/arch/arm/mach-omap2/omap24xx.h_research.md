# Research: sources/linux/arch/arm/mach-omap2/omap24xx.h

## Purpose
Defines core OMAP24xx physical base addresses for interconnects, interrupt controllers, PRCM/control blocks, DSP windows, mailbox, camera, and security accelerators.

## Important APIs/Data Structures
- Base macros such as `L4_24XX_BASE`, `L4_WK_243X_BASE`, `L3_24XX_BASE`.
- Peripheral bases for IC, IVA interrupt controller, PRCM/CM/PRM, SDRC/SMS/GPMC, DSP regions, mailbox, camera, and security blocks.

## Control Flow
Header only. These constants feed early mapping and subsystem setup elsewhere.

## Dependencies
- None local; used extensively by `iomap.h`, `io.c`, and device-specific code.

## Integration Points
- `iomap.h` translates many of these physical bases into early virtual mappings.
- `io.c` and restart/ID paths use them to seed global TAP, SDRC, and PRCM base pointers.

## Risks
- Any physical-base drift from silicon docs would break foundational early MMIO access.
- The file intentionally mixes 2420 and 2430 constants, so callers must pick the matching subset.

## Test/Build Signals
- Header-only.
- Indirectly validated by successful early boot and peripheral access on OMAP24xx systems.
