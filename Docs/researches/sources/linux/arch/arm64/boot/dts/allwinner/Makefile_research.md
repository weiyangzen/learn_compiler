# Research: sources/linux/arch/arm64/boot/dts/allwinner/Makefile

## Purpose
This Makefile is a vendor-local manifest for ARM64 device tree builds. It decides which DTBs are emitted when `CONFIG_ARCH_SUNXI` is enabled and therefore acts as the handoff between Kconfig-selected platform support and concrete board description artifacts. The list is large but structurally simple: every board is appended directly to the same `dtb-$(CONFIG_ARCH_SUNXI)` variable.

## Important APIs/Data Structures
The primary interface is the `dtb-$(CONFIG_ARCH_SUNXI) += ...` assignment, which appends board-specific DTB targets into Kbuild's device-tree target list. The important data structure is the flat list of board names, here covering a wide Allwinner matrix spanning A64, H5, H6, H313, H616, H618, H700, A527, H728, and T527 based boards. There are no callable functions; the file is declarative build metadata consumed by the device-tree build rules.

## Control Flow
During `make dtbs` or any higher-level target that depends on DTBs, Kbuild enters this directory from `arch/arm64/boot/dts/Makefile`, evaluates the Kconfig gate, and expands the matching `dtb-*` variables. If the gate is on, each listed stem becomes a `*.dtb` build target that is compiled from the corresponding DTS source through the standard DTC pipeline. The list is large but structurally simple: every board is appended directly to the same `dtb-$(CONFIG_ARCH_SUNXI)` variable.

## Dependencies
The file depends on the top-level ARM64 DTS recursion in `arch/arm64/boot/dts/Makefile`, the Kconfig symbol `CONFIG_ARCH_SUNXI`, matching `*.dts` or overlay sources in the same subtree, and the generic kernel DTC rules. Any extra flags or overlay aggregations only work because Kbuild and `scripts/Makefile.lib` recognize those naming conventions.

## Integration Points
Integration is entirely through Kbuild variable naming: the vendor directory is pulled in by its parent DTS Makefile, the selected DTB names become part of the architecture-wide `dtbs` target, and downstream packaging steps such as `image.fit` can then consume the generated board blobs. The board naming also becomes part of distribution and CI expectations because release jobs often request specific DTB filenames directly.

## Risks
The size of the board list is the main maintenance risk. New boards are easy to miss, removed boards are easy to leave behind, and grouping is only implied by naming prefixes rather than enforced by structure.

## Test/Build Signals
With `CONFIG_ARCH_SUNXI=y`, the DTB count from this directory should match the manifest closely and cover multiple SoC generations. CI failures often show up as a missing single board in a very large batch.
