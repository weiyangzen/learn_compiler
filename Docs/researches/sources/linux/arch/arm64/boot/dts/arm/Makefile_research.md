# Research: sources/linux/arch/arm64/boot/dts/arm/Makefile

## Purpose
This Makefile is a vendor-local manifest for ARM64 device tree builds. It decides which DTBs are emitted when `CONFIG_ARCH_VEXPRESS` is enabled and therefore acts as the handoff between Kconfig-selected platform support and concrete board description artifacts. The file groups several related reference-platform families under one Kconfig gate, but still uses only the standard `dtb-*` manifest form.

## Important APIs/Data Structures
The primary interface is the `dtb-$(CONFIG_ARCH_VEXPRESS) += ...` assignment, which appends board-specific DTB targets into Kbuild's device-tree target list. The important data structure is the flat list of board names, here covering Arm reference and simulation platforms such as Foundation, Juno, RTSM, FVP, Corstone1000, Morello, and Zena CSS. There are no callable functions; the file is declarative build metadata consumed by the device-tree build rules.

## Control Flow
During `make dtbs` or any higher-level target that depends on DTBs, Kbuild enters this directory from `arch/arm64/boot/dts/Makefile`, evaluates the Kconfig gate, and expands the matching `dtb-*` variables. If the gate is on, each listed stem becomes a `*.dtb` build target that is compiled from the corresponding DTS source through the standard DTC pipeline. The file groups several related reference-platform families under one Kconfig gate, but still uses only the standard `dtb-*` manifest form.

## Dependencies
The file depends on the top-level ARM64 DTS recursion in `arch/arm64/boot/dts/Makefile`, the Kconfig symbol `CONFIG_ARCH_VEXPRESS`, matching `*.dts` or overlay sources in the same subtree, and the generic kernel DTC rules. Any extra flags or overlay aggregations only work because Kbuild and `scripts/Makefile.lib` recognize those naming conventions.

## Integration Points
Integration is entirely through Kbuild variable naming: the vendor directory is pulled in by its parent DTS Makefile, the selected DTB names become part of the architecture-wide `dtbs` target, and downstream packaging steps such as `image.fit` can then consume the generated board blobs. The board naming also becomes part of distribution and CI expectations because release jobs often request specific DTB filenames directly.

## Risks
Reference-platform manifests often serve CI, emulation, and documentation use cases simultaneously. A naming or inventory regression here can break tests even if no end-user hardware is affected.

## Test/Build Signals
Signals include successful generation of the common Foundation and Juno DTBs plus whichever newer model platforms are expected by arm64 reference-platform CI.
