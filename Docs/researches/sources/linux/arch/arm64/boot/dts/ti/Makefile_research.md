# Research: sources/linux/arch/arm64/boot/dts/ti/Makefile

## Purpose
This Makefile is the Texas Instruments K3-family DTB and DTBO build manifest for arm64. It spans multiple SoC generations, evaluation boards, carrier boards, overlays, and build-time overlay application tests.

## Important APIs/data structures
The file uses `dtb-$(CONFIG_ARCH_K3) += ...` for base DTBs and stand-alone overlays, `*-dtbs := <base>.dtb <overlay>.dtbo` for derived overlay-application outputs, and a final `dtb- += ...` list to force build-time test artifacts when `CONFIG_OF_ALL_DTBS` is in play. `DTC_FLAGS := -@` globally enables overlay support and symbol generation.

## Control flow
Kbuild gathers all K3 base and overlay artifacts, then synthesizes many composed DTBs to validate realistic hardware combinations such as camera modules, PCIe endpoint modes, fan add-ons, storage routing, and audio overlays.

## Dependencies
It depends on TI K3 DTS/DTBO sources, overlay-capable dtc invocation, and the `CONFIG_ARCH_K3` build configuration.

## Integration points
This file is the main integration hub for TI arm64 board descriptions, overlay examples, and automated composition tests covering AM62x, AM64x, AM65x, J72xx, J721e/s2, J722s, J784s4, and related derivatives.

## Risks
Because overlay names are reused across related boards, tuple maintenance is the key risk. The file also mixes production artifacts with explicit build-time validation outputs, so edits must preserve that distinction.

## Test/build signals
The strongest signal is successful generation of both the base DTBs/DTBOs and the many derived `.dtb` overlay application tests. The global `DTC_FLAGS := -@` is itself a build signal for overlay readiness.
