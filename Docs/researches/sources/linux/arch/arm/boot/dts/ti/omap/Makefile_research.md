# Research: sources/linux/arch/arm/boot/dts/ti/omap/Makefile

## Purpose
This file is the large TI OMAP-family DTB manifest covering OMAP2/3/4/5, AM33xx, AM43xx, DRA7xx, and TI81xx systems. It also defines overlay-derived outputs and overlay-capable DTC flags for BeagleBone-class boards.

## Important APIs/Data Structures
The makefile uses several `dtb-$(CONFIG_...) += ...` groups, overlay helper variables like `am57xx-evm-dtbs := base.dtb overlay.dtbo`, a `dtb- += ...` block for build-time test-only artifacts, and per-target `DTC_FLAGS_* += -@` assignments to enable overlay symbols.

## Control Flow
Kbuild evaluates each SoC-family config symbol and appends the associated base DTBs and selected overlay artifacts. Overlay helper variables describe composite outputs, while `DTC_FLAGS_* += -@` ensures overlay-capable base trees expose symbol metadata needed for plugin application.

## Dependencies
It depends on a broad set of DTS and overlay files, the TI architecture config matrix, and DT build rules that understand overlay composition. The overlay-capable targets additionally depend on `dtc` support for the `-@` symbol-generation flag.

## Integration Points
This makefile is the main integration surface for TI ARM board support in the DTS build. It ties together classic OMAP phones/tablets, AM335x/AM43xx industrial boards, and DRA7/AM57 overlay workflows used by BeagleBone and IDK-style systems.

## Risks
The file mixes plain DTBs, overlays, and build-time-only synthetic targets, so maintenance mistakes can have subtle effects on downstream packaging. Incorrect `-@` coverage is a specific risk because overlays may compile but fail to apply correctly if the base DTB lacks symbols.

## Test/Build Signals
A full TI OMAP-family `dtbs` build is the core signal, especially for overlay-enabled targets. Additional confidence comes from verifying that base DTBs with `DTC_FLAGS_* += -@` actually support their intended overlays at boot or with overlay tooling.
