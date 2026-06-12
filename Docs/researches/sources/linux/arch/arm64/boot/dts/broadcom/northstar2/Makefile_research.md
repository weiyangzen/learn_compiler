# Research: sources/linux/arch/arm64/boot/dts/broadcom/northstar2/Makefile

## Purpose
This Makefile is a vendor-local manifest for ARM64 device tree builds. It decides which DTBs are emitted when `CONFIG_ARCH_BCM_IPROC` is enabled and therefore acts as the handoff between Kconfig-selected platform support and concrete board description artifacts. The directory participates in Broadcom recursion but contributes only two iProc-gated DTBs.

## Important APIs/Data Structures
The primary interface is the `dtb-$(CONFIG_ARCH_BCM_IPROC) += ...` assignment, which appends board-specific DTB targets into Kbuild's device-tree target list. The important data structure is the flat list of board names, here covering the `ns2-svk` and `ns2-xmc` Northstar2 boards. There are no callable functions; the file is declarative build metadata consumed by the device-tree build rules.

## Control Flow
During `make dtbs` or any higher-level target that depends on DTBs, Kbuild enters this directory from `arch/arm64/boot/dts/Makefile`, evaluates the Kconfig gate, and expands the matching `dtb-*` variables. If the gate is on, each listed stem becomes a `*.dtb` build target that is compiled from the corresponding DTS source through the standard DTC pipeline. The directory participates in Broadcom recursion but contributes only two iProc-gated DTBs.

## Dependencies
The file depends on the top-level ARM64 DTS recursion in `arch/arm64/boot/dts/Makefile`, the Kconfig symbol `CONFIG_ARCH_BCM_IPROC`, matching `*.dts` or overlay sources in the same subtree, and the generic kernel DTC rules. Any extra flags or overlay aggregations only work because Kbuild and `scripts/Makefile.lib` recognize those naming conventions.

## Integration Points
Integration is entirely through Kbuild variable naming: the vendor directory is pulled in by its parent DTS Makefile, the selected DTB names become part of the architecture-wide `dtbs` target, and downstream packaging steps such as `image.fit` can then consume the generated board blobs. The board naming also becomes part of distribution and CI expectations because release jobs often request specific DTB filenames directly.

## Risks
Because this file shares `CONFIG_ARCH_BCM_IPROC` with the Stingray subdirectory, a change that breaks one subtree may not be obvious if the other still produces DTBs and makes the config symbol look healthy overall.

## Test/Build Signals
Validation should ensure both Northstar2 outputs exist, not just that some iProc DTB was built somewhere under Broadcom.
