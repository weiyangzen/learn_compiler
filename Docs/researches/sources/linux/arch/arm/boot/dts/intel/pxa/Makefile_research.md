# Research: sources/linux/arch/arm/boot/dts/intel/pxa/Makefile

## Purpose
Lists DTB targets for Intel/Marvell PXA300-based Raumfeld devices.

## Important APIs/Data Structures
Uses `dtb-$(CONFIG_ARCH_PXA)` to add six `pxa300-raumfeld-*` DTBs.

## Control Flow
All six targets are conditionally enabled together via `CONFIG_ARCH_PXA`.

## Dependencies
Depends on the corresponding Raumfeld DTS files and on the surrounding ARM DTS build rules.

## Integration Points
This leaf makefile provides the PXA slice of the Intel ARM DTS subtree. It is a narrow manifest aimed at a single product family with multiple device roles.

## Risks
Because the file is short and product-specific, it is easy to overlook if boards are renamed or variants are added elsewhere. The broad `CONFIG_ARCH_PXA` gate may also outlive the exact board mix listed here.

## Test/Build Signals
Expected outputs are the six `pxa300-raumfeld-*` DTBs under PXA-enabled builds. Any divergence is likely caused by DTS source drift or stale target names.
