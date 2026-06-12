# Research: sources/linux/arch/arm/boot/dts/hisilicon/Makefile

## Purpose
Enumerates DTB targets for several distinct HiSilicon ARM platform families.

## Important APIs/Data Structures
Uses multiple family-specific `dtb-$(CONFIG_ARCH_...)` variables: `CONFIG_ARCH_HI3xxx`, `CONFIG_ARCH_HIP01`, `CONFIG_ARCH_HIP04`, `CONFIG_ARCH_HISI`, `CONFIG_ARCH_HIX5HD2`, and `CONFIG_ARCH_SD5203`.

## Control Flow
Each configuration symbol independently enables a small set of DTBs, reflecting that this subtree covers several unrelated HiSilicon SoCs rather than a single uniform platform family.

## Dependencies
Depends on the listed `.dts` files and on the correctness of the corresponding architecture Kconfig symbols.

## Integration Points
The makefile serves as a compact index of HiSilicon board coverage under the ARM DT tree and lets the parent manifest recurse into a subtree that internally fans out by several family switches.

## Risks
Multi-family manifests can become misleading if board files move between architecture symbols or if symbols are retired. The small per-family lists make omissions easy to miss in build coverage reviews.

## Test/Build Signals
A DTB build for enabled HiSilicon families should emit the `hi*`, `hip*`, `hisi-*`, and `sd5203.dtb` targets listed here. Incorrect symbol mapping usually appears as unexpectedly absent outputs rather than syntax failures.
