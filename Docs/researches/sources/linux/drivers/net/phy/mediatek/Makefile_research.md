# Research: sources/linux/drivers/net/phy/mediatek/Makefile

## Purpose

This Makefile maps MediaTek PHY Kconfig symbols to the object files built under `drivers/net/phy/mediatek`.

## Important APIs and Data Structures

- `obj-$(CONFIG_MEDIATEK_2P5GE_PHY) += mtk-2p5ge.o` builds the MediaTek 2.5GbE PHY driver.
- `obj-$(CONFIG_MEDIATEK_GE_PHY) += mtk-ge.o` builds the non-built-in MediaTek gigabit PHY driver.
- `obj-$(CONFIG_MEDIATEK_GE_SOC_PHY) += mtk-ge-soc.o` builds the SoC built-in gigabit PHY driver.
- `obj-$(CONFIG_MTK_NET_PHYLIB) += mtk-phy-lib.o` builds the shared MediaTek PHY helper library selected by the concrete driver configs.

## Control Flow

Kbuild evaluates each `obj-*` assignment after Kconfig resolution. Enabled symbols build their corresponding object either built-in or as a module according to the tristate value. The shared helper object is built whenever `CONFIG_MTK_NET_PHYLIB` is selected.

## Dependencies

The Makefile depends directly on the Kconfig symbols defined in the sibling Kconfig file. It assumes the named C sources exist in the same directory and that any driver selecting common helper symbols also selects `MTK_NET_PHYLIB`.

## Integration Points

- This file connects the MediaTek PHY Kconfig entries to actual compilation units.
- `mtk-2p5ge.o` and `mtk-ge-soc.o` use shared MediaTek helper APIs from `mtk-phy-lib.o`, so the Kconfig `select MTK_NET_PHYLIB` path is important.
- The parent PHY Makefile includes this directory when MediaTek PHY support is part of the kernel build tree.

## Risks

- Adding a source file without a matching `obj-*` entry leaves it unbuilt.
- Enabling a driver that calls common helper functions without enabling `mtk-phy-lib.o` would cause link failures.
- Object names must remain synchronized with source filenames and module metadata in the driver sources.

## Test and Build Signals

Build signals are straightforward: enabling each MediaTek PHY Kconfig symbol should produce the matching object, module builds should generate the expected module object, and enabling any concrete MediaTek driver should also build `mtk-phy-lib.o`. Disabling all visible MediaTek PHY drivers should leave this directory with no driver objects selected.
