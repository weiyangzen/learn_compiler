# Research: sources/linux/drivers/media/platform/microchip/Makefile

## Purpose
This Makefile maps Microchip media Kconfig symbols to the objects that implement the ISC, XISC, common ISC support, and CSI2DC drivers.

## Important APIs/data structures
`microchip-isc-objs` contains the SAMA5D2 front end. `microchip-xisc-objs` contains the SAMA7G5 front end. `microchip-isc-common-objs` bundles the shared base, clock, and scaler implementations. The final `obj-*` lines bind these object groups to `CONFIG_VIDEO_MICROCHIP_ISC_BASE`, `CONFIG_VIDEO_MICROCHIP_ISC`, `CONFIG_VIDEO_MICROCHIP_XISC`, and `CONFIG_VIDEO_MICROCHIP_CSI2DC`.

## Control flow
Kbuild first creates common support when `VIDEO_MICROCHIP_ISC_BASE` is enabled, then builds the SoC-specific or bridge modules selected by the user. ISC and XISC front ends depend on exported symbols from the common object group.

## Dependencies
The file depends on Kconfig ensuring common support is selected for ISC/XISC. It also assumes module names match the Kconfig help text: `microchip-isc`, `microchip-xisc`, and `microchip-csi2dc`.

## Integration points
This is the build integration point between the source files in this directory and the kernel media-platform build. Shared symbols from `microchip-isc-common.o` are used by both SoC drivers.

## Risks
If the hidden common symbol is not selected, ISC/XISC links would miss common functions. Object grouping also means common-code changes can affect both SoC modules even when only one front end is actively tested.

## Test/build signals
The main signal is successful modular and built-in compilation for all four symbols. Link checks should confirm that exported common symbols resolve for `microchip-isc.o` and `microchip-xisc.o`.
