# Research: sources/linux/include/linux/fsl/guts.h

## Purpose
`guts.h` maps Freescale global utilities and reset/power-management registers and provides helper macros for SoC-level mux, clock, and DMA controls.

## Important APIs/Data Structures
`struct ccsr_guts` is a packed register map covering POR status, GPIO, pin mux, device disable, power management, reset, version, RCW status, IO delay, PAMU, clock divide, DMA, eLBC, DDR, and SerDes registers. For `CONFIG_PPC_86xx`, helpers `guts_set_dmacr()` and `guts_set_pmuxcr_dma()` update DMA mux fields. The file also defines PMUX/CLKDVDR masks and begins RCPM register maps such as `struct ccsr_rcpm_v1`.

## Control Flow
Platform code maps GUTS registers, reads SoC status, and updates mux/clock/power fields through big-endian MMIO helpers.

## Dependencies
It includes `linux/types.h` and `linux/io.h`, and uses architecture-specific configuration conditionals.

## Integration Points
PowerPC Freescale platform setup, DMA routing, clock configuration, reset/power-management, and board-specific initialization consume these definitions.

## Risks
The comments warn not all registers exist on all chips; accessing absent registers can fault or misconfigure hardware. Endianness and packed offsets must match the SoC manual.

## Test/Build Signals
PowerPC platform builds, boot on supported SoCs, DMA mux behavior, suspend/resume, clock output setup, and register offset validation are key signals.
