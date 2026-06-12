# Research: sources/linux/arch/mips/bcm47xx/Makefile

## Purpose
This Makefile lists the core BCM47xx architecture objects that provide interrupt, boot, serial, timing, board-detection, button, LED, and workaround support.

## Important APIs/Data Structures
- `obj-y += irq.o prom.o serial.o setup.o time.o`
- `obj-y += board.o buttons.o leds.o workarounds.o`

## Control Flow
No runtime control flow; it is a Kbuild aggregation file.

## Dependencies
- Kbuild and the corresponding source files.

## Integration Points
Defines the build composition for the BCM47xx architecture directory.

## Risks
- Any omission here drops a core architecture service for all BCM47xx boards.

## Test/Build Signals
- Successful BCM47xx compilation and linkage.
