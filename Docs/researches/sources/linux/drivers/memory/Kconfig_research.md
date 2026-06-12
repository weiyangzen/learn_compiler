# Research: sources/linux/drivers/memory/Kconfig

## Purpose
This Kconfig file defines the "Memory Controller drivers" menu and all selectable memory-controller-related configuration symbols for the directory. It controls which embedded DRAM, SRAM, external bus, and memory fabric drivers can be built.

## Important APIs/Data Structures
The key symbols are `MEMORY`, `DDR`, `ARM_PL172_MPMC`, `ATMEL_EBI`, `BRCMSTB_DPFE`, `BRCMSTB_MEMC`, `TI_AEMIF`, `TI_EMIF`, `OMAP_GPMC`, `OMAP_GPMC_DEBUG`, `TI_EMIF_SRAM`, `FPGA_DFL_EMIF`, `MVEBU_DEVBUS`, `FSL_CORENET_CF`, `FSL_IFC`, `JZ4780_NEMC`, `MTK_SMI`, `DA8XX_DDRCTL`, `PL353_SMC`, `RENESAS_RPCIF`, `STM32_FMC2_EBI`, and `STM32_OMM`. It also sources the Samsung and Tegra memory-controller submenus.

## Control Flow
`menuconfig MEMORY` gates the entire file. Inside `if MEMORY`, individual configs define prompt type, defaults, architecture or `COMPILE_TEST` dependencies, selected helper subsystems, and help text. Some symbols are hidden support symbols such as `DDR`, while most are user-visible tristate or bool driver selections. The file ends by including subordinate Kconfig files for `drivers/memory/samsung` and `drivers/memory/tegra`.

## Dependencies
Dependencies tie drivers to architecture families, OF support, AMBA, SRAM, HAS_IOMEM, MFD syscon helpers, reset controllers, regmap MMIO, FPGA DFL, and SoC-specific symbols. Select statements pull in required helper code such as `DDR`, `MFD_SYSCON`, `MFD_ATMEL_SMC`, `GPIOLIB`, `REGMAP_MMIO`, and `RESET_CONTROLLER`.

## Integration Points
The selected symbols map directly to objects in `drivers/memory/Makefile`. Architecture Kconfig files expose or default these options for supported SoCs. Device-tree based platforms depend on these selections to compile drivers matching memory-controller compatible strings.

## Risks
Incorrect dependencies can expose drivers to build environments lacking required APIs, while overly strict dependencies reduce compile-test coverage. Defaults such as `ARCH_AT91` or `ARCH_BRCMSTB` influence built-in kernel images for SoC platforms. `select` usage must remain accurate because it bypasses dependency prompts for helper subsystems.

## Test/Build Signals
Build validation should include `allyesconfig`/`allmodconfig` style coverage with `COMPILE_TEST`, architecture-specific configs for AT91, Broadcom STB, OMAP/TI, Renesas, STM32, MediaTek, and subdirectory menu inclusion for Samsung and Tegra. Kconfig warnings about unmet direct dependencies or recursive selects would signal integration issues.
