# Research: sources/linux/arch/arm/boot/dts/airoha/Makefile

## Purpose
Defines the ARM DTB build target for the Airoha EN7523 evaluation board.

## Important APIs/Data Structures
Uses a single `dtb-$(CONFIG_ARCH_AIROHA)` assignment to publish `en7523-evb.dtb` as the build product for this vendor subtree.

## Control Flow
The control flow is declarative: Kbuild only includes the DTB target if `CONFIG_ARCH_AIROHA` is enabled in the configuration.

## Dependencies
Depends on the generic ARM DTS recursion plus the existence of `en7523-evb.dts` and its includes. No local helper macros or overlays are defined here.

## Integration Points
This makefile is the narrow integration point between the parent ARM DTS tree and the single currently listed Airoha board description.

## Risks
A one-target manifest is simple but easy to neglect; if the board file is renamed or more variants are added without updating this file, the build matrix becomes incomplete.

## Test/Build Signals
A successful `make dtbs` with `CONFIG_ARCH_AIROHA=y` should emit `en7523-evb.dtb`. Failure usually indicates a missing source file or DTS syntax issue rather than makefile logic complexity.
