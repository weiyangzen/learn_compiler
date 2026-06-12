# Research: sources/linux/arch/arm64/boot/dts/amd/Makefile

## Purpose
This Makefile is a vendor-local manifest for ARM64 device tree builds. It decides which DTBs are emitted when `CONFIG_ARCH_PENSANDO` is enabled and therefore acts as the handoff between Kconfig-selected platform support and concrete board description artifacts. This file is slightly unusual because it serves two architecture symbols: `CONFIG_ARCH_PENSANDO` and `CONFIG_ARCH_SEATTLE` each append their own DTB set.

## Important APIs/Data Structures
The primary interface is the `dtb-$(CONFIG_ARCH_PENSANDO) += ...` assignment, which appends board-specific DTB targets into Kbuild's device-tree target list. The important data structure is the flat list of board names, here covering Pensando `elba-asic` plus Seattle `amd-overdrive-rev-b0` and `amd-overdrive-rev-b1` boards through two separate config gates. There are no callable functions; the file is declarative build metadata consumed by the device-tree build rules.

## Control Flow
During `make dtbs` or any higher-level target that depends on DTBs, Kbuild enters this directory from `arch/arm64/boot/dts/Makefile`, evaluates the Kconfig gate, and expands the matching `dtb-*` variables. If the gate is on, each listed stem becomes a `*.dtb` build target that is compiled from the corresponding DTS source through the standard DTC pipeline. This file is slightly unusual because it serves two architecture symbols: `CONFIG_ARCH_PENSANDO` and `CONFIG_ARCH_SEATTLE` each append their own DTB set.

## Dependencies
The file depends on the top-level ARM64 DTS recursion in `arch/arm64/boot/dts/Makefile`, the Kconfig symbol `CONFIG_ARCH_PENSANDO`, matching `*.dts` or overlay sources in the same subtree, and the generic kernel DTC rules. Any extra flags or overlay aggregations only work because Kbuild and `scripts/Makefile.lib` recognize those naming conventions.

## Integration Points
Integration is entirely through Kbuild variable naming: the vendor directory is pulled in by its parent DTS Makefile, the selected DTB names become part of the architecture-wide `dtbs` target, and downstream packaging steps such as `image.fit` can then consume the generated board blobs. The board naming also becomes part of distribution and CI expectations because release jobs often request specific DTB filenames directly.

## Risks
Mixed ownership is the main risk. A maintainer focused on one AMD-associated platform can accidentally ignore the second gate, and build coverage can look healthy even if one family stopped being emitted.

## Test/Build Signals
Validation should check both branches independently: `elba-asic.dtb` under `CONFIG_ARCH_PENSANDO=y`, and the two Overdrive revisions under `CONFIG_ARCH_SEATTLE=y`.
