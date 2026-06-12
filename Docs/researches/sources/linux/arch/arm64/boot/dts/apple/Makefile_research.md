# Research: sources/linux/arch/arm64/boot/dts/apple/Makefile

## Purpose
This Makefile is a vendor-local manifest for ARM64 device tree builds. It decides which DTBs are emitted when `CONFIG_ARCH_APPLE` is enabled and therefore acts as the handoff between Kconfig-selected platform support and concrete board description artifacts. The manifest is flat but semantically grouped by Apple SoC generation and product code prefixes. It intentionally does not recurse into subdirectories or define overlay bundles here.

## Important APIs/Data Structures
The primary interface is the `dtb-$(CONFIG_ARCH_APPLE) += ...` assignment, which appends board-specific DTB targets into Kbuild's device-tree target list. The important data structure is the flat list of board names, here covering a large Apple device matrix from early `s5l8960x` and `t7000` systems through newer `t600x`, `t602x`, `t8103`, `t8112`, and related product-specific board IDs. The manifest is flat but semantically grouped by Apple SoC generation and product code prefixes. It intentionally does not recurse into subdirectories or define overlay bundles here.

## Control Flow
During `make dtbs` or any higher-level target that depends on DTBs, Kbuild enters this directory from `arch/arm64/boot/dts/Makefile`, evaluates the Kconfig gate, and expands the matching `dtb-*` variables. If the gate is on, each listed stem becomes a `*.dtb` build target that is compiled from the corresponding DTS source through the standard DTC pipeline. The manifest is flat but semantically grouped by Apple SoC generation and product code prefixes. It intentionally does not recurse into subdirectories or define overlay bundles here.

## Dependencies
The file depends on the top-level ARM64 DTS recursion in `arch/arm64/boot/dts/Makefile`, the Kconfig symbol `CONFIG_ARCH_APPLE`, matching `*.dts` or overlay sources in the same subtree, and the generic kernel DTC rules. Any extra flags or overlay aggregations only work because Kbuild and `scripts/Makefile.lib` recognize those naming conventions.

## Integration Points
Integration is entirely through Kbuild variable naming: the vendor directory is pulled in by its parent DTS Makefile, the selected DTB names become part of the architecture-wide `dtbs` target, and downstream packaging steps such as `image.fit` can then consume the generated board blobs. The board naming also becomes part of distribution and CI expectations because release jobs often request specific DTB filenames directly.

## Risks
This file is effectively the shipping inventory for Apple arm64 device trees. The long flat list is easy to merge incorrectly, and board-code naming is opaque enough that missing or duplicated entries may not be obvious without hardware knowledge.

## Test/Build Signals
The most useful signal is a DTB inventory check: when `CONFIG_ARCH_APPLE=y`, the output should cover every product code listed here. Because filenames are the public contract, CI should catch missing stems even if the underlying DTS sources still parse.
