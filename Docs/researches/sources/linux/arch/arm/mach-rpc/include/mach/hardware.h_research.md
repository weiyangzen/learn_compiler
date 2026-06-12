# Research: sources/linux/arch/arm/mach-rpc/include/mach/hardware.h

## Purpose
Defines the Acorn RiscPC physical and virtual hardware address map used throughout the machine support code.

## Important APIs/Data Structures
- Declares major regions such as `RPC_RAM_*`, `EASI_*`, `IO_*`, `SCREEN_*`, and `UNCACHEABLE_ADDR`.
- Defines base addresses for major blocks including `VIDC_BASE`, `IOMD_BASE`, `IOC_BASE`, expansion-card windows, floppy DMA, and PC-style I/O.
- Supplies resource-size constants for podules and the network slot.
- `vidc_writel()` is a convenience MMIO macro for the VIDC block.

## Control Flow
No runtime flow. These constants are consumed by IRQ, DMA, ecard, timer, and decompressor code to form MMIO pointers and resource ranges.

## Dependencies
Includes `mach/memory.h` for cache-flush region definitions and assumes the Acorn virtual mapping scheme.

## Integration Points
This header underpins almost every RPC source file in the subset, especially DMA, ecard, IRQ, time, and decompression helpers.

## Risks
It is the machine memory map contract. Any wrong constant cascades into broken IRQs, DMA, framebuffer, decompressor output, or resource reservation.

## Test/Build Signals
Validation is indirect: the whole RPC platform depends on these addresses matching the hardware and mapping setup.
