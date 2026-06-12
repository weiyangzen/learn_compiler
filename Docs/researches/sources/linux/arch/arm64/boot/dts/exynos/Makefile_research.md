# Research: sources/linux/arch/arm64/boot/dts/exynos/Makefile

## Purpose
This Makefile is a vendor-local manifest for ARM64 device tree builds. It decides which DTBs are emitted when `CONFIG_ARCH_EXYNOS` is enabled and therefore acts as the handoff between Kconfig-selected platform support and concrete board description artifacts. Besides the direct Exynos board list, the file uses `subdir-y += axis` and `subdir-y += google` so closely related vendor namespaces can contribute their own DTB manifests under the same arm64 DTS tree.

## Important APIs/Data Structures
The primary interface is the `dtb-$(CONFIG_ARCH_EXYNOS) += ...` assignment, which appends board-specific DTB targets into Kbuild's device-tree target list. The important data structure is the flat list of board names, here covering core Samsung Exynos and ExynosAuto boards from Exynos5433 through Exynos2200 and automotive variants, while also recursing into `axis` and `google` subdirectories. Besides the direct Exynos board list, the file uses `subdir-y += axis` and `subdir-y += google` so closely related vendor namespaces can contribute their own DTB manifests under the same arm64 DTS tree.

## Control Flow
During `make dtbs` or any higher-level target that depends on DTBs, Kbuild enters this directory from `arch/arm64/boot/dts/Makefile`, evaluates the Kconfig gate, and expands the matching `dtb-*` variables. If the gate is on, each listed stem becomes a `*.dtb` build target that is compiled from the corresponding DTS source through the standard DTC pipeline. Besides the direct Exynos board list, the file uses `subdir-y += axis` and `subdir-y += google` so closely related vendor namespaces can contribute their own DTB manifests under the same arm64 DTS tree.

## Dependencies
The file depends on the top-level ARM64 DTS recursion in `arch/arm64/boot/dts/Makefile`, the Kconfig symbol `CONFIG_ARCH_EXYNOS`, matching `*.dts` or overlay sources in the same subtree, and the generic kernel DTC rules. Any extra flags or overlay aggregations only work because Kbuild and `scripts/Makefile.lib` recognize those naming conventions.

## Integration Points
Integration is entirely through Kbuild variable naming: the vendor directory is pulled in by its parent DTS Makefile, the selected DTB names become part of the architecture-wide `dtbs` target, and downstream packaging steps such as `image.fit` can then consume the generated board blobs. The board naming also becomes part of distribution and CI expectations because release jobs often request specific DTB filenames directly.

## Risks
The mixed direct-plus-recursive structure means a maintainer can change Samsung DTBs in this file while forgetting sibling vendor families that conceptually ride the Exynos ecosystem. The list also spans many SoC generations with different pinctrl conventions and peripheral expectations.

## Test/Build Signals
Good signals include the direct Exynos DTBs plus recursive output from `axis` and `google`. When `CONFIG_ARCH_EXYNOS=y`, CI should verify both the legacy Samsung boards and the Google GS101-specific targets that come from the child directory.
