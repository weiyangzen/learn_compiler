# Research: sources/linux/arch/arm64/boot/dts/broadcom/Makefile

## Purpose
This Makefile is a vendor-local manifest for ARM64 device tree builds. It decides which DTBs are emitted when `CONFIG_ARCH_BCM2835` is enabled and therefore acts as the handoff between Kconfig-selected platform support and concrete board description artifacts. This file also sets `DTC_FLAGS := -@`, explicitly enabling overlay symbol support for the Broadcom DTS subtree, and uses `subdir-y` to recurse into three Broadcom subfamilies.

## Important APIs/Data Structures
The primary interface is the `dtb-$(CONFIG_ARCH_BCM2835) += ...` assignment, which appends board-specific DTB targets into Kbuild's device-tree target list. The important data structure is the flat list of board names, here covering Raspberry Pi-class BCM2711, BCM2712, and BCM2837 DTBs, plus recursive Broadcom chipset families under `bcmbca`, `northstar2`, and `stingray`. This file also sets `DTC_FLAGS := -@`, explicitly enabling overlay symbol support for the Broadcom DTS subtree, and uses `subdir-y` to recurse into three Broadcom subfamilies.

## Control Flow
During `make dtbs` or any higher-level target that depends on DTBs, Kbuild enters this directory from `arch/arm64/boot/dts/Makefile`, evaluates the Kconfig gate, and expands the matching `dtb-*` variables. If the gate is on, each listed stem becomes a `*.dtb` build target that is compiled from the corresponding DTS source through the standard DTC pipeline. This file also sets `DTC_FLAGS := -@`, explicitly enabling overlay symbol support for the Broadcom DTS subtree, and uses `subdir-y` to recurse into three Broadcom subfamilies.

## Dependencies
The file depends on the top-level ARM64 DTS recursion in `arch/arm64/boot/dts/Makefile`, the Kconfig symbol `CONFIG_ARCH_BCM2835`, matching `*.dts` or overlay sources in the same subtree, and the generic kernel DTC rules. Any extra flags or overlay aggregations only work because Kbuild and `scripts/Makefile.lib` recognize those naming conventions.

## Integration Points
Integration is entirely through Kbuild variable naming: the vendor directory is pulled in by its parent DTS Makefile, the selected DTB names become part of the architecture-wide `dtbs` target, and downstream packaging steps such as `image.fit` can then consume the generated board blobs. The board naming also becomes part of distribution and CI expectations because release jobs often request specific DTB filenames directly.

## Risks
The overlay flag makes this file more than a plain board list. Removing `-@` would not necessarily break raw DTB compilation, but it would break overlay-capable workflows and downstream tooling that expect symbol sections. The mixed use of direct boards and subdirectories also increases the chance of assuming all Broadcom targets are under one config symbol when they are not.

## Test/Build Signals
Signals include both Raspberry Pi DTB outputs and continued recursion into the three subdirectories. If overlays later fail to apply at runtime or their symbol tables disappear, `DTC_FLAGS := -@` is a key suspect.
