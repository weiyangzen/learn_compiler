# Research: sources/linux/arch/arm/boot/dts/nxp/vf/Makefile

## Purpose
This makefile lists the supported Vybrid VF500/VF610 DTBs for ARM builds. It is the build manifest for NXP/Freescale VF610-family board descriptions.

## Important APIs/Data Structures
The central construct is `dtb-$(CONFIG_SOC_VF610) += ...`. The associated data is a flat list of evaluation, Toradex, Cosmic, and Zodiac Inflight Innovation board DTBs.

## Control Flow
Kbuild includes the listed DTBs only when `CONFIG_SOC_VF610` is enabled. Each target is then compiled from its DTS source by the standard ARM DTB rules.

## Dependencies
It depends on the VF610 DTS files existing and on the relevant SoC Kconfig being active. Many of those DTS files in turn depend on `vf610-pinfunc.h` for pin mux definitions.

## Integration Points
The file integrates with ARM `dtbs` builds, board support packaging, and hardware validation for Vybrid systems. It is also the canonical place maintainers touch when enabling a new VF610 board DTS.

## Risks
Because it is only a target list, omissions are common: a board DTS can exist but never build if it is not listed here. Incorrect config scoping would also hide DTBs from multi-platform kernel builds.

## Test/Build Signals
The basic signal is successful DTB generation with `CONFIG_SOC_VF610=y`. Runtime confidence requires booting representative VF610 boards and validating that pinmux and peripheral descriptions match the hardware.
