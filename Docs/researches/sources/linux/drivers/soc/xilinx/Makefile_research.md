# Research: sources/linux/drivers/soc/xilinx/Makefile

## Purpose
Maps Xilinx SoC Kconfig symbols to the corresponding driver object files.

## Important APIs/Data Structures
Contains `obj-$(CONFIG_ZYNQMP_POWER) += zynqmp_power.o` and `obj-$(CONFIG_XLNX_EVENT_MANAGER) += xlnx_event_manager.o`.

## Control Flow
There is no runtime flow. Kbuild includes each object when its Kconfig symbol is enabled.

## Dependencies
Depends on the Xilinx SoC Kconfig symbols and standard kernel build rules.

## Integration Points
Links the ZynqMP power-management driver and Xilinx event manager into the kernel when selected.

## Risks
The object list must remain synchronized with Kconfig; a symbol rename or source rename would silently drop build coverage until caught by configuration builds.

## Test/Build Signals
With `CONFIG_ZYNQMP_POWER=y`, `zynqmp_power.o` should be built; with `CONFIG_XLNX_EVENT_MANAGER=y`, `xlnx_event_manager.o` should be built.
