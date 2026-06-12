# Research: sources/linux/drivers/interconnect/imx/Makefile

## Purpose
This Makefile maps i.MX interconnect Kconfig symbols to the common helper object and SoC-specific platform driver objects.

## Important APIs/Data Structures
It defines composite object names: `imx-interconnect-objs := imx.o`, plus one composite object for each i.MX8M SoC source file. `obj-$(CONFIG_INTERCONNECT_IMX*)` rules add those composites to the build.

## Control Flow
The kernel build includes `imx-interconnect.o` when `CONFIG_INTERCONNECT_IMX` is enabled. SoC modules such as `imx8mm-interconnect.o` are included only when their matching Kconfig symbol is enabled.

## Dependencies
The file depends on the Kconfig symbols from `imx/Kconfig` and on source files in the same directory. Runtime dependencies are handled in code through platform driver binding.

## Integration Points
The built common helper exports `imx_icc_register()` and `imx_icc_unregister()` for the SoC driver objects. SoC modules refer to platform aliases such as `platform:imx8mm-interconnect`.

## Risks
The file uses inconsistent horizontal spacing, but the object mappings are clear. If common helper and SoC modules are built with incompatible tristate choices, symbol availability depends on kernel module dependency handling.

## Test/Build Signals
Build success validates that each composite object has its corresponding `.o` file and that SoC drivers resolve common helper exports.
