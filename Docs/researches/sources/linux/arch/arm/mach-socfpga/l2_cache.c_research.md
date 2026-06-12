# Research: sources/linux/arch/arm/mach-socfpga/l2_cache.c

## Purpose
This file enables and clears interrupt state for SoCFPGA L2 ECC hardware on both older and Arria10 variants. It is the platform-side initialization hook used before generic EDAC code takes over.

## Important APIs/Data Structures
The relevant APIs are `socfpga_init_l2_ecc()` and `socfpga_init_arria10_l2_ecc()`. Important constants are the compatible strings for locating the ECC block in DT, the Arria10 System Manager IRQ mask/clear offsets, and the Arria10 L2 ECC control bits.

## Control Flow
Both entry points find the appropriate DT node, map its register space, and abort with logged errors on failure. The generic SoCFPGA path simply writes `0x01` to enable ECC, while the Arria10 path also verifies `sys_manager_base_addr`, clears pending IRQs, unmasks the L2 ECC interrupt, and then enables ECC in the dedicated block.

## Dependencies
It depends on DT nodes for the ECC blocks, `socfpga.c` having initialized `sys_manager_base_addr` on Arria10, and optional EDAC-related configuration in the Makefile. MMIO register semantics are hard-coded from the hardware block.

## Integration Points
`socfpga.c` calls these initializers during machine IRQ setup when the relevant EDAC Kconfig symbols are enabled. They are the boot-time bridge between platform MMIO and the generic ECC/EDAC drivers.

## Risks
Incorrect ordering around interrupt clear/unmask can trigger false ECC interrupts early in boot. The Arria10 path is also sensitive to the system manager being mapped before this code runs.

## Test/Build Signals
Build signals include successful linkage when EDAC support is enabled. Runtime validation is enabled ECC without early interrupt noise and working downstream EDAC behavior.
