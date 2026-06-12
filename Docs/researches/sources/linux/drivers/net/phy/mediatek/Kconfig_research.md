# Research: sources/linux/drivers/net/phy/mediatek/Kconfig

## Purpose

This Kconfig fragment defines MediaTek PHY driver configuration symbols for 2.5GbE PHYs, non-built-in gigabit PHYs, SoC built-in gigabit PHYs, and a shared MediaTek PHY library symbol.

## Important APIs and Data Structures

- `CONFIG_MEDIATEK_2P5GE_PHY` enables the MediaTek built-in 2.5Gb Ethernet PHY driver. It depends on ARM64 MediaTek platforms or compile testing and selects `MTK_NET_PHYLIB`.
- `CONFIG_MEDIATEK_GE_PHY` enables support for non-built-in MediaTek gigabit PHYs such as mt7530/mt7531 and selects `MTK_NET_PHYLIB`.
- `CONFIG_MEDIATEK_GE_SOC_PHY` enables SoC built-in gigabit PHYs for MT7981/MT7988 and related Airoha IDs. It depends on ARM64 or compile testing plus platform/NVMEM requirements, selects `MTK_NET_PHYLIB`, and selects `PHY_PACKAGE`.
- `CONFIG_MTK_NET_PHYLIB` is a hidden tristate selected by the concrete drivers to build common MediaTek PHY helper code.

## Control Flow

Kconfig evaluation exposes the three user-visible tristate driver options according to architecture and dependency constraints. Selecting either MediaTek 2.5G or gigabit driver pulls in the shared library. Selecting the SoC gigabit driver also pulls in PHY package support, which is required by the MT7988 multi-PHY package handling used by the corresponding source file.

## Dependencies

The fragment depends on architecture symbols such as `ARM64`, `ARCH_MEDIATEK`, and `ARCH_AIROHA`, NVMEM support through `NVMEM_MTK_EFUSE`, generic `COMPILE_TEST`, and the hidden library symbol `MTK_NET_PHYLIB`.

## Integration Points

- The matching Makefile uses these config symbols to decide whether to build `mtk-2p5ge.o`, `mtk-ge.o`, `mtk-ge-soc.o`, and `mtk-phy-lib.o`.
- `CONFIG_MEDIATEK_GE_SOC_PHY` integrates with PHY package support for shared state among package members.
- The dependency on NVMEM for MediaTek SoC PHYs matches the calibration-data requirements in the SoC gigabit driver.

## Risks

- Overly strict architecture or NVMEM dependencies can hide drivers from valid test configurations; overly loose dependencies can allow builds without required calibration infrastructure.
- Since `MTK_NET_PHYLIB` is hidden and selected, any source file using shared helper symbols must ensure one of the selecting drivers is enabled or the Makefile links the library correctly.
- `COMPILE_TEST` expands build coverage but does not guarantee runtime dependencies such as efuse data or firmware are present.

## Test and Build Signals

Build signals include expected object selection for `m`, `y`, and disabled states, successful allmodconfig or compile-test builds, and no missing shared-library symbols when enabling individual MediaTek PHY drivers. Configuration review should verify that SoC PHY options are visible on intended ARM64 MediaTek/Airoha platforms and under `COMPILE_TEST`.
