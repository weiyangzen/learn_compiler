# Research: sources/linux/arch/arm64/boot/dts/amlogic/Makefile

## Purpose
This Makefile is a vendor-local manifest for ARM64 device tree builds. It decides which DTBs are emitted when `CONFIG_ARCH_MESON` is enabled and therefore acts as the handoff between Kconfig-selected platform support and concrete board description artifacts. In addition to the base DTB list, the file defines overlay bundle variables such as `meson-g12a-fbx8am-brcm-dtbs` and `meson-g12b-a311d-khadas-vim3-ts050-dtbs`, which pair a base board DTB with one or more `*.dtbo` overlays.

## Important APIs/Data Structures
The primary interface is the `dtb-$(CONFIG_ARCH_MESON) += ...` assignment, which appends board-specific DTB targets into Kbuild's device-tree target list. The important data structure is the flat list of board names, here covering a broad Meson and Amlogic board set across A1, AXG, G12A, G12B, GXBB, GXL, GXM, S4, SM1, A4, A5, C3, S6, S7, S7D, and T7 families. In addition to the base DTB list, the file defines overlay bundle variables such as `meson-g12a-fbx8am-brcm-dtbs` and `meson-g12b-a311d-khadas-vim3-ts050-dtbs`, which pair a base board DTB with one or more `*.dtbo` overlays.

## Control Flow
During `make dtbs` or any higher-level target that depends on DTBs, Kbuild enters this directory from `arch/arm64/boot/dts/Makefile`, evaluates the Kconfig gate, and expands the matching `dtb-*` variables. If the gate is on, each listed stem becomes a `*.dtb` build target that is compiled from the corresponding DTS source through the standard DTC pipeline. In addition to the base DTB list, the file defines overlay bundle variables such as `meson-g12a-fbx8am-brcm-dtbs` and `meson-g12b-a311d-khadas-vim3-ts050-dtbs`, which pair a base board DTB with one or more `*.dtbo` overlays.

## Dependencies
The file depends on the top-level ARM64 DTS recursion in `arch/arm64/boot/dts/Makefile`, the Kconfig symbol `CONFIG_ARCH_MESON`, matching `*.dts` or overlay sources in the same subtree, and the generic kernel DTC rules. Any extra flags or overlay aggregations only work because Kbuild and `scripts/Makefile.lib` recognize those naming conventions.

## Integration Points
Integration is entirely through Kbuild variable naming: the vendor directory is pulled in by its parent DTS Makefile, the selected DTB names become part of the architecture-wide `dtbs` target, and downstream packaging steps such as `image.fit` can then consume the generated board blobs. The board naming also becomes part of distribution and CI expectations because release jobs often request specific DTB filenames directly.

## Risks
Overlay bundles add a second layer of coupling beyond plain DTB manifests. A base board rename, overlay rename, or mismatch between bundle names and listed `dtb-*` outputs can leave overlay-enabled products partially built or built with the wrong composition.

## Test/Build Signals
Good build signals include both the raw board DTBs and the composite overlay-derived DTB targets. For Amlogic, verification should check that overlay bundles expand into both `*.dtbo` artifacts and the synthetic board-specific `*.dtb` outputs listed in the manifest.
