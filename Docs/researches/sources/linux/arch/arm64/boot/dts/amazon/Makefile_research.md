# Research: sources/linux/arch/arm64/boot/dts/amazon/Makefile

## Purpose
This Makefile is a vendor-local manifest for ARM64 device tree builds. It decides which DTBs are emitted when `CONFIG_ARCH_ALPINE` is enabled and therefore acts as the handoff between Kconfig-selected platform support and concrete board description artifacts. The manifest is split into two explicit lines, one per SoC generation, but still feeds the same Kbuild target variable.

## Important APIs/Data Structures
The primary interface is the `dtb-$(CONFIG_ARCH_ALPINE) += ...` assignment, which appends board-specific DTB targets into Kbuild's device-tree target list. The important data structure is the flat list of board names, here covering the Alpine v2 and v3 evaluation platforms. There are no callable functions; the file is declarative build metadata consumed by the device-tree build rules.

## Control Flow
During `make dtbs` or any higher-level target that depends on DTBs, Kbuild enters this directory from `arch/arm64/boot/dts/Makefile`, evaluates the Kconfig gate, and expands the matching `dtb-*` variables. If the gate is on, each listed stem becomes a `*.dtb` build target that is compiled from the corresponding DTS source through the standard DTC pipeline. The manifest is split into two explicit lines, one per SoC generation, but still feeds the same Kbuild target variable.

## Dependencies
The file depends on the top-level ARM64 DTS recursion in `arch/arm64/boot/dts/Makefile`, the Kconfig symbol `CONFIG_ARCH_ALPINE`, matching `*.dts` or overlay sources in the same subtree, and the generic kernel DTC rules. Any extra flags or overlay aggregations only work because Kbuild and `scripts/Makefile.lib` recognize those naming conventions.

## Integration Points
Integration is entirely through Kbuild variable naming: the vendor directory is pulled in by its parent DTS Makefile, the selected DTB names become part of the architecture-wide `dtbs` target, and downstream packaging steps such as `image.fit` can then consume the generated board blobs. The board naming also becomes part of distribution and CI expectations because release jobs often request specific DTB filenames directly.

## Risks
The naming here reflects SoC generation in the DTB stem. If generation naming shifts in DTS without matching this manifest, boot packages lose one family silently.

## Test/Build Signals
The build signal is the presence of `alpine-v2-evp.dtb` and `alpine-v3-evp.dtb` under the Amazon DTS output directory when Alpine support is enabled.
