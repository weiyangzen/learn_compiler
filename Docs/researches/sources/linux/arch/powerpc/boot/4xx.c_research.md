# Research: sources/linux/arch/powerpc/boot/4xx.c

## Purpose
This file implements shared IBM 4xx/44x boot-wrapper fixups. It reads hardware controller registers directly to derive memory size, clock trees, EBC mappings, and reset behavior, then patches the boot-time device tree to match real hardware state.

## Important APIs / Data Structures
Key functions are `ibm4xx_sdram_fixup_memsize()`, `ibm440spe_fixup_memsize()`, `ibm4xx_denali_fixup_memsize()`, `ibm44x_dbcr_reset()`, `ibm4xx_quiesce_eth()`, `ibm4xx_fixup_ebc_ranges()`, and the clock fixups `ibm440gp_fixup_clocks()`, `ibm440ep_fixup_clocks()`, `ibm440gx_fixup_clocks()`, and `ibm440spe_fixup_clocks()`. Internally it uses DCR register definitions and helper macros from `dcr.h` plus device-tree fixup functions from the boot-wrapper runtime.

## Control Flow
Most functions follow a common pattern: read DCRs or SPRs, decode controller-specific bitfields, derive a memory or clock result, and push that result into the flattened device tree via `dt_fixup_*()` or `setprop()`. `ibm4xx_denali_fixup_memsize()` includes error paths that call `fatal()` when the DDR controller is misconfigured. `ibm44x_dbcr_reset()` instead issues a reset by manipulating `DBCR0`.

## Dependencies
It depends on the boot-wrapper runtime headers (`types.h`, `ops.h`, `reg.h`, `dcr.h`) and on board wrappers that provide board-specific clock constants and select which fixups to run.

## Integration Points
Many board files in this subset set `platform_ops.fixups` to wrappers that call these helpers. The functions are therefore the shared hardware-decoding layer beneath Sequoia, Rainier, Yosemite, Bamboo, Sam440ep, Taishan, Katmai, and Warp.

## Risks
These fixups encode silicon-specific register layouts and errata assumptions. Wrong clock constants, unsupported BAS encodings, or incorrect `model` handling for Denali memory can produce wrong device-tree data and lead to non-booting kernels or broken early I/O.

## Test / Build Signals
Build signals are compilation of 44x-related boot wrapper objects. Runtime validation comes from correct memory sizing, UART frequencies, Ethernet quiesce behavior, and successful reboot/reset on affected boards.
