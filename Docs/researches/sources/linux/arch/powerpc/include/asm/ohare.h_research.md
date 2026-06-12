# Research: sources/linux/arch/powerpc/include/asm/ohare.h

## Purpose
Defines register offsets and feature-control bits for the legacy O'Hare I/O controller used on older PowerMac-class systems.

## Important APIs/data structures
- `OHARE_MBCR` and `OHARE_FCR` locate the controller registers.
- `OH_*` bit macros describe SCC, media-bay, IDE, MESH, floppy, IOBUS, and VIA control bits.
- `PBOOK_FEATURES` and `STARMAX_FEATURES` provide platform-specific composite values.

## Control flow
There is no code here; platform drivers read and write the feature-control register using these masks to enable or reset embedded peripherals and media-bay functions.

## Dependencies
Pure macro header with no direct includes.

## Integration points
Consumed by PowerMac platform and feature-management code that knows how to map the O'Hare MMIO block.

## Risks
Comments explicitly note several guessed or unverified bits. Incorrect use can power-cycle the wrong peripheral or leave legacy devices inaccessible.

## Test/build signals
Signals come from successful PowerMac builds and runtime enablement of IDE, SCC, and media-bay features on O'Hare-based hardware.
