# Research: sources/linux/arch/arm/boot/dts/st/Makefile

## Purpose
This makefile is the DTB manifest for ST and ST-derived ARM platforms including Nomadik, SPEAr, STi, STM32, and Ux500-based boards. It also defines numerous overlay-composed DTB outputs for STM32MP systems.

## Important APIs/Data Structures
The file combines several `dtb-$(CONFIG_...) += ...` lists with many `*-dtbs := base.dtb overlay.dtbo` helper variables. It also includes overlay-produced `.dtb` and `.dtbo` artifacts directly in the `CONFIG_ARCH_STM32` build list.

## Control Flow
Kbuild conditionally appends plain board DTBs for each ST family. For STM32 overlays, helper variables describe base-plus-overlay combinations, and the final derived `.dtb` plus raw `.dtbo` outputs are all exposed as build artifacts.

## Dependencies
It depends on a large body of DTS and DT overlay sources, overlay-aware DTB build rules, and multiple architecture config symbols. The STM32 portion additionally depends on consistent pairing between helper variables and emitted target names.

## Integration Points
This file is central to ST ARM DT packaging, especially for STM32MP boards that support modular displays and add-on hardware via overlays. It also integrates with build-time `CONFIG_OF_ALL_DTBS` style coverage by exposing many artifacts explicitly.

## Risks
The overlay-heavy STM32 section is the highest-risk area because name drift or base/overlay mismatches can silently generate the wrong variant DTB. The file also contains enough repeated patterns that copy/paste mistakes are plausible.

## Test/Build Signals
The strongest build signal is a full `make ARCH=arm dtbs` across the enabled ST families, because overlay generation exercises more of the DT pipeline than plain lists do. Functional confidence requires booting at least some STM32 overlay variants in addition to base boards.
