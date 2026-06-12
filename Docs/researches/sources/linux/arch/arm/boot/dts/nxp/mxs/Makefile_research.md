# Research: sources/linux/arch/arm/boot/dts/nxp/mxs/Makefile

## Purpose
This file enumerates i.MX23 and i.MX28 machine DTBs for the MXS ARM platform family. It is the authoritative build list for legacy Freescale/NXP MXS boards under `arch/arm`.

## Important APIs/Data Structures
The only real interface is `dtb-$(CONFIG_ARCH_MXS) += ...`, populated with many `imx23-*` and `imx28-*` targets. The list itself is the data structure Kbuild consumes.

## Control Flow
If `CONFIG_ARCH_MXS` is enabled, every listed DTS source is scheduled for DTB compilation. No subdirectory recursion or overlay composition is present here.

## Dependencies
It depends on the MXS board DTS files named in the list and on common ARM DTS build rules. The referenced pinctrl headers such as `imx23-pinfunc.h` and `imx28-pinfunc.h` sit one layer below these board descriptions.

## Integration Points
The makefile integrates with `make dtbs`, distribution packaging, and any test matrix that boots MXS boards. It also acts as a discoverability index for supported upstream MXS boards.

## Risks
Long flat DTB lists tend to accumulate dead boards, naming inconsistencies, and forgotten additions. Because the file has no grouping by SoC beyond naming, maintainers must rely on convention to keep i.MX23 and i.MX28 variants coherent.

## Test/Build Signals
The primary signal is whether all listed MXS DTBs compile when `CONFIG_ARCH_MXS=y`. Boot testing is still required because many failures in shared pinctrl or peripheral descriptions are only visible on hardware.
