# Research: sources/linux/arch/arm/mach-rpc/include/mach/irqs.h

## Purpose
Enumerates the Acorn RiscPC IRQ and FIQ numbering scheme.

## Important APIs/Data Structures
- Defines named IRQ numbers for printer, battery, floppy, timers, expansion cards, keyboard, DMA channels, and serial/IDE functions.
- Defines FIQ source numbers and `FIQ_START`.
- Sets `NR_IRQS` to `128`.

## Control Flow
No executable flow exists. Other files consume these constants when requesting IRQs, building resource tables, or setting FIQ handlers.

## Dependencies
Standalone numeric header used by IRQ, DMA, machine, and device-definition code.

## Integration Points
Central to `irq.c`, `dma.c`, `riscpc.c`, and any Acorn peripheral user that needs stable interrupt IDs.

## Risks
Wrong numbering would break interrupt routing across the whole platform.

## Test/Build Signals
Validated indirectly through successful interrupt registration and correct IRQ delivery on RPC hardware.
