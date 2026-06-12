# Research: sources/linux/arch/arm/boot/dts/marvell/Makefile

## Purpose
Collects DTB targets for a broad Marvell ARM portfolio, including MMP, Orion5x, Armada 370/38x/XP, Dove, and Kirkwood systems.

## Important APIs/Data Structures
Important structures are multiple `dtb-$(CONFIG_ARCH_...)` and `dtb-$(CONFIG_MACH_...)` groups, each corresponding to a Marvell SoC family. The file is essentially a large board catalog keyed by architecture/machine symbols.

## Control Flow
Different Marvell families append their board DTBs independently based on the active configuration symbols. This allows one subtree to cover consumer NAS devices, routers, development boards, and enterprise appliances under a shared vendor umbrella.

## Dependencies
Depends on a large number of Marvell board DTS files and on the family-specific Kconfig symbols remaining stable. No subordinate recursion is used within the file segment provided.

## Integration Points
This makefile is the Marvell vendor manifest for ARM DT builds. It centralizes an especially diverse set of platforms and is therefore an important integration point for board coverage across older ARM NAS and networking hardware.

## Risks
The large flat lists are difficult to audit and easy to stale. Because many boards differ only by suffix, copy/paste mistakes or omissions are plausible, and missing targets can quietly reduce test coverage for families that are no longer heavily exercised.

## Test/Build Signals
A successful build emits the relevant `pxa*`, `orion5x-*`, `armada-*`, `dove-*`, and `kirkwood-*` outputs for enabled symbols. The primary diagnostics for manifest drift are absent artifacts or DTC failures in individual board files.
