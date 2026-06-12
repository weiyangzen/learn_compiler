# Research: sources/linux/arch/arm/boot/dts/vt8500/Makefile

## Purpose
This makefile enumerates WonderMedia/VIA VT8500-family DTBs for ARM builds. It is the device-tree output manifest for several older WM85xx/WM89xx systems.

## Important APIs/Data Structures
It uses `dtb-$(CONFIG_ARCH_VT8500) += ...` with six board targets. The list covers multiple related SoC families under the same architecture umbrella.

## Control Flow
If `CONFIG_ARCH_VT8500` is enabled, all listed DTS files are compiled into DTBs. There is no extra logic in the makefile itself.

## Dependencies
It depends on the listed DTS files and the VT8500 architecture config. Shared include files for those older SoCs are transitive dependencies.

## Integration Points
The makefile integrates the VT8500 family into ARM multi-platform `dtbs` builds. It also acts as the support inventory for this small legacy platform set.

## Risks
Older legacy platforms often have thin continuous testing, so stale DTS entries or subtle regressions may go unnoticed. The manifest itself is simple, so most risk is operational rather than structural.

## Test/Build Signals
The build signal is successful generation of all listed VT8500-family DTBs. Hardware boot tests on representative WM85xx and WM89xx systems are the useful runtime signals.
