# Research: sources/linux/drivers/net/ethernet/mediatek/Makefile

## Purpose

This Makefile defines how MediaTek Ethernet driver objects are assembled from the source files in this directory. It maps Kconfig symbols to the main SoC Ethernet composite object, optional WED support, debugfs support, standalone WED operations, and STAR EMAC support.

## Important APIs/Data Structures

- `obj-$(CONFIG_NET_MEDIATEK_SOC) += mtk_eth.o` builds the main MediaTek SoC Ethernet driver as a composite object when enabled.
- `mtk_eth-y` always includes `mtk_eth_soc.o`, `mtk_eth_path.o`, `mtk_ppe.o`, `mtk_ppe_debugfs.o`, and `mtk_ppe_offload.o` in the composite.
- `mtk_eth-$(CONFIG_NET_MEDIATEK_SOC_WED)` conditionally adds `mtk_wed.o`, `mtk_wed_mcu.o`, and `mtk_wed_wo.o`.
- `ifdef CONFIG_DEBUG_FS` conditionally adds `mtk_wed_debugfs.o` when WED is enabled and debugfs support is present.
- `obj-$(CONFIG_NET_MEDIATEK_SOC_WED) += mtk_wed_ops.o` builds WED operations as a separate object controlled by the WED symbol.
- `obj-$(CONFIG_NET_MEDIATEK_STAR_EMAC) += mtk_star_emac.o` builds the separate STAR EMAC driver.

## Control Flow

Kbuild first decides whether `CONFIG_NET_MEDIATEK_SOC` is enabled. If so, it links the core SoC Ethernet files into `mtk_eth.o`. If `CONFIG_NET_MEDIATEK_SOC_WED` is enabled, WED implementation files are appended to the same composite object, and `mtk_wed_ops.o` is built separately. If `CONFIG_DEBUG_FS` is set, the WED debugfs file is also appended. The STAR EMAC target is independent and follows `CONFIG_NET_MEDIATEK_STAR_EMAC`.

## Dependencies

The file depends on Kbuild composite object semantics and on symbols declared in the sibling Kconfig. The object list assumes that `mtk_eth_soc.o` provides the main platform driver, `mtk_eth_path.o` provides path mux helpers used by it, PPE files provide offload support, WED files provide optional wireless dispatch integration, and STAR EMAC is a different driver path.

## Integration Points

- `mtk_eth_soc.c` and `mtk_eth_path.c` are always linked together for the main SoC driver, so path setup functions can be called from MAC configuration without separate module exports.
- PPE support is built unconditionally into `mtk_eth.o` when the main driver is enabled, matching the runtime SoC capability checks in the driver.
- WED files are conditionally linked in two places: implementation pieces inside `mtk_eth.o` and `mtk_wed_ops.o` as a separate object.
- Debugfs integration for WED is tied to both WED enablement and global `CONFIG_DEBUG_FS`.

## Risks

- `mtk_ppe_debugfs.o` is always in `mtk_eth-y`, unlike `mtk_wed_debugfs.o`; this relies on the PPE debugfs source itself handling `CONFIG_DEBUG_FS` appropriately.
- Adding a new helper used by `mtk_eth_soc.c` requires updating this composite object list or the build will fail at link time.
- WED has both composite and standalone objects; symbol ownership must remain clear to avoid unresolved references or duplicate definitions.
- The Makefile does not encode source-level dependencies, so mismatches with Kconfig selections surface only during compilation/linking.

## Test/Build Signals

- Enabling `CONFIG_NET_MEDIATEK_SOC` should compile and link `mtk_eth.o` from the core, path, and PPE objects.
- Enabling `CONFIG_NET_MEDIATEK_SOC_WED` should add the WED objects and build `mtk_wed_ops.o`.
- Enabling `CONFIG_DEBUG_FS` with WED should include `mtk_wed_debugfs.o`.
- Enabling `CONFIG_NET_MEDIATEK_STAR_EMAC` should compile `mtk_star_emac.o` without requiring the main SoC driver.
