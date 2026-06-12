# Research: sources/linux/arch/powerpc/boot/4xx.h

## Purpose
This header declares the shared 4xx boot-wrapper helper functions implemented in `4xx.c`.

## Important APIs / Data Structures
It exports memory-size fixups, reset and Ethernet helpers, EBC range fixup, and clock fixups for several 440 variants: `ibm4xx_sdram_fixup_memsize()`, `ibm440spe_fixup_memsize()`, `ibm4xx_denali_fixup_memsize()`, `ibm44x_dbcr_reset()`, `ibm4xx_quiesce_eth()`, `ibm4xx_fixup_ebc_ranges()`, `ibm440gp_fixup_clocks()`, `ibm440ep_fixup_clocks()`, `ibm440gx_fixup_clocks()`, and `ibm440spe_fixup_clocks()`.

## Control Flow
There is no runtime flow in the header itself. Board wrappers include it and choose the subset of helpers appropriate for their SOC and firmware quirks.

## Dependencies
The header assumes `u32` is available from surrounding includes and that `4xx.c` is built into the boot-wrapper library.

## Integration Points
This file is the compile-time interface between board-specific `cuboot-*` wrappers and the shared 4xx hardware fixup implementation.

## Risks
The main risk is prototype drift or mis-selection of helpers by board wrappers, especially where similarly named 440EP/GX/SPE fixups differ in clock topology assumptions.

## Test / Build Signals
Successful compilation of the 4xx board wrappers against `4xx.c` is the immediate build signal.
