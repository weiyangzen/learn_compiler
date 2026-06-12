# Research: sources/linux/arch/arm64/boot/dts/blaize/Makefile

## Purpose
This Makefile is a vendor-local manifest for ARM64 device tree builds. It decides which DTBs are emitted when `CONFIG_ARCH_BLAIZE` is enabled and therefore acts as the handoff between Kconfig-selected platform support and concrete board description artifacts. This is a one-board declarative manifest with no overlays or recursion.

## Important APIs/Data Structures
The primary interface is the `dtb-$(CONFIG_ARCH_BLAIZE) += ...` assignment, which appends board-specific DTB targets into Kbuild's device-tree target list. The important data structure is the flat list of board names, here covering the `blaize-blzp1600-cb2` board. This is a one-board declarative manifest with no overlays or recursion.

## Control Flow
During `make dtbs` or any higher-level target that depends on DTBs, Kbuild enters this directory from `arch/arm64/boot/dts/Makefile`, evaluates the Kconfig gate, and expands the matching `dtb-*` variables. If the gate is on, each listed stem becomes a `*.dtb` build target that is compiled from the corresponding DTS source through the standard DTC pipeline. This is a one-board declarative manifest with no overlays or recursion.

## Dependencies
The file depends on the top-level ARM64 DTS recursion in `arch/arm64/boot/dts/Makefile`, the Kconfig symbol `CONFIG_ARCH_BLAIZE`, matching `*.dts` or overlay sources in the same subtree, and the generic kernel DTC rules. Any extra flags or overlay aggregations only work because Kbuild and `scripts/Makefile.lib` recognize those naming conventions.

## Integration Points
Integration is entirely through Kbuild variable naming: the vendor directory is pulled in by its parent DTS Makefile, the selected DTB names become part of the architecture-wide `dtbs` target, and downstream packaging steps such as `image.fit` can then consume the generated board blobs. The board naming also becomes part of distribution and CI expectations because release jobs often request specific DTB filenames directly.

## Risks
The risk is operational rather than structural: if the sole board name changes, nothing else in the directory compensates for it.

## Test/Build Signals
Build success means one output DTB with the exact manifest stem.
