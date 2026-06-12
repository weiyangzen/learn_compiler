# Research: sources/linux/drivers/phy/ingenic/Kconfig

## Purpose
This Kconfig file declares the `PHY_INGENIC_USB` option for USB PHY support on Ingenic JZ-series and X-series SoCs.

## Important APIs/Data Structures
The sole symbol is `PHY_INGENIC_USB`, a tristate option that selects `GENERIC_PHY` and depends on `MIPS || COMPILE_TEST`, `USB_SUPPORT`, and `HAS_IOMEM`.

## Control Flow
When the symbol is enabled, kbuild includes the Ingenic USB PHY object through the directory Makefile. As a tristate, it can be built in or as a module.

## Dependencies
The option constrains normal builds to MIPS platforms while permitting compile-test coverage elsewhere. USB support and MMIO access are required.

## Integration Points
The symbol is consumed by `drivers/phy/ingenic/Makefile` to build `phy-ingenic-usb.o`. It controls availability of the Generic PHY provider used by Ingenic USB controller nodes.

## Risks
The option is broad across multiple Ingenic SoC generations, so source-level SoC data must carry hardware differences. Kconfig does not select any clock/reset helper symbols directly, so those must be satisfied by broader kernel dependencies.

## Test/Build Signals
Build signals are successful `CONFIG_PHY_INGENIC_USB=y` and `m` builds under MIPS and `COMPILE_TEST`, with the expected object or module emitted.
