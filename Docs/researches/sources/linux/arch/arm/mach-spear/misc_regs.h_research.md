# Research: sources/linux/arch/arm/mach-spear/misc_regs.h

## Purpose
This header defines the SPEAr3xx-family miscellaneous register base and the DMA channel configuration register address. It is a small address helper used by the PL080 DMA mux logic.

## Important APIs/Data Structures
The file exports `MISC_BASE` and `DMA_CHN_CFG`. `DMA_CHN_CFG` is the MMIO register that `pl080.c` programs to select which peripheral signal is wired onto each DMA request line.

## Control Flow
There is no runtime flow in the header. Its constants are consumed by code that performs direct MMIO reads and writes.

## Dependencies
It depends on `spear.h` for the virtual base-address definitions. The values are meaningful only on the relevant SPEAr family variants that expose the misc register block at that mapped location.

## Integration Points
`pl080.c` is the direct consumer in this subset. The header keeps DMA mux register addressing out of the DMA logic itself.

## Risks
The file is simple, so the main risk is using it on the wrong family or with stale virtual base mappings. Since the constants drive raw MMIO, a bad address would misprogram unrelated hardware.

## Test/Build Signals
Build success is the main signal. Runtime confirmation comes indirectly from PL080 request-line muxing working as expected.
