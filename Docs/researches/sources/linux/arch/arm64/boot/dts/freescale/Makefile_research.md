# Research: sources/linux/arch/arm64/boot/dts/freescale/Makefile

## Purpose
This Makefile is a vendor-local manifest for ARM64 device tree builds. It decides which DTBs are emitted when `CONFIG_ARCH_LAYERSCAPE` is enabled and therefore acts as the handoff between Kconfig-selected platform support and concrete board description artifacts. This file is unusually rich: it serves both `CONFIG_ARCH_LAYERSCAPE` and `CONFIG_ARCH_MXC`, defines many per-target `DTC_FLAGS_*` overrides, and uses `*-dtbs` aggregation variables to combine base DTBs with overlays into synthetic board-specific outputs.

## Important APIs/Data Structures
The primary interface is the `dtb-$(CONFIG_ARCH_LAYERSCAPE) += ...` assignment, which appends board-specific DTB targets into Kbuild's device-tree target list. The important data structure is the flat list of board names, here covering a very large mixed inventory of Layerscape and i.MX boards, overlay-derived DTBs, per-target DTC warning suppressions, and several synthetic bundle targets. This file is unusually rich: it serves both `CONFIG_ARCH_LAYERSCAPE` and `CONFIG_ARCH_MXC`, defines many per-target `DTC_FLAGS_*` overrides, and uses `*-dtbs` aggregation variables to combine base DTBs with overlays into synthetic board-specific outputs.

## Control Flow
During `make dtbs` or any higher-level target that depends on DTBs, Kbuild enters this directory from `arch/arm64/boot/dts/Makefile`, evaluates the Kconfig gate, and expands the matching `dtb-*` variables. If the gate is on, each listed stem becomes a `*.dtb` build target that is compiled from the corresponding DTS source through the standard DTC pipeline. This file is unusually rich: it serves both `CONFIG_ARCH_LAYERSCAPE` and `CONFIG_ARCH_MXC`, defines many per-target `DTC_FLAGS_*` overrides, and uses `*-dtbs` aggregation variables to combine base DTBs with overlays into synthetic board-specific outputs.

## Dependencies
The file depends on the top-level ARM64 DTS recursion in `arch/arm64/boot/dts/Makefile`, the Kconfig symbol `CONFIG_ARCH_LAYERSCAPE`, matching `*.dts` or overlay sources in the same subtree, and the generic kernel DTC rules. Any extra flags or overlay aggregations only work because Kbuild and `scripts/Makefile.lib` recognize those naming conventions.

## Integration Points
Integration is entirely through Kbuild variable naming: the vendor directory is pulled in by its parent DTS Makefile, the selected DTB names become part of the architecture-wide `dtbs` target, and downstream packaging steps such as `image.fit` can then consume the generated board blobs. The board naming also becomes part of distribution and CI expectations because release jobs often request specific DTB filenames directly.

## Risks
This is one of the highest-risk DTS manifests in the set because it mixes two major product families, many board variants, multiple overlay composition patterns, and targeted DTC warning suppressions. A local-looking edit can change overlay packaging, disable a warning suppression needed for legacy sources, or break only one variant derived from a base DTB. The reuse of shared overlay files across several synthetic outputs raises coupling further.

## Test/Build Signals
Good signals include successful generation of both Layerscape and i.MX artifacts, presence of expected `*.dtbo` files where overlays are listed, and continued acceptance of boards that rely on `-Wno-interrupt_map` or `-@`. Failures often surface only in a subset of synthesized DTBs, so inventory-based verification is essential.
