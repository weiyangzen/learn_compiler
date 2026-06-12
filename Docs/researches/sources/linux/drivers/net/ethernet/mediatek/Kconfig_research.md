# Research: sources/linux/drivers/net/ethernet/mediatek/Kconfig

## Purpose

This Kconfig fragment exposes MediaTek Ethernet driver choices to kernel configuration. It gates the vendor submenu, selects required common subsystems for the MediaTek SoC Gigabit Ethernet driver, adds a derived WED helper option, and provides a separate STAR EMAC option.

## Important APIs/Data Structures

- `config NET_VENDOR_MEDIATEK` is the vendor-level boolean menu entry. It depends on MediaTek/Airoha architectures, MT7621/MT7620 SoCs, or `COMPILE_TEST`.
- `config NET_MEDIATEK_SOC_WED` is a derived boolean used for Wireless Ethernet Dispatch support. It depends on `ARCH_MEDIATEK || COMPILE_TEST` and defaults to enabled whenever `NET_MEDIATEK_SOC` is not `n`.
- `config NET_MEDIATEK_SOC` is the tristate for "MediaTek SoC Gigabit Ethernet support". It selects `PINCTRL`, `PHYLINK`, `DIMLIB`, `GENERIC_ALLOCATOR`, `PAGE_POOL`, `PAGE_POOL_STATS`, `PCS_MTK_LYNXI`, and `REGMAP_MMIO`.
- `config NET_MEDIATEK_STAR_EMAC` is a separate tristate for STAR Ethernet MAC support and selects `PHYLIB` plus `REGMAP_MMIO`.

## Control Flow

Configuration first enables `NET_VENDOR_MEDIATEK` only on relevant platforms or compile-test builds. Inside the vendor block, selecting `NET_MEDIATEK_SOC` makes the main SoC Ethernet module available and automatically pulls in phylink, page-pool, DIM, allocator, PCS, pinctrl, and regmap support needed by the implementation. `NET_MEDIATEK_SOC_WED` follows the main SoC option unless the main option is disabled, while `NET_MEDIATEK_STAR_EMAC` remains independent.

## Dependencies

The vendor menu depends on platform symbols: `ARCH_MEDIATEK`, `ARCH_AIROHA`, `SOC_MT7621`, `SOC_MT7620`, or `COMPILE_TEST`. The main SoC driver intentionally has `depends on NET_DSA || !NET_DSA`, which is always satisfiable but allows references to DSA conditionals in the driver while preserving menu visibility. The selected dependencies correspond to APIs used by the MediaTek source files: phylink for MAC/PHY state, DIMLIB for interrupt moderation, page pool for RX/XDP buffers, generic allocator for SRAM rings, and PCS_MTK_LYNXI for SGMII PCS creation.

## Integration Points

- `NET_MEDIATEK_SOC` drives the `mtk_eth.o` object composition in the sibling Makefile.
- `NET_MEDIATEK_SOC_WED` controls inclusion of WED-related objects and the standalone `mtk_wed_ops.o`.
- `NET_MEDIATEK_STAR_EMAC` controls compilation of `mtk_star_emac.o`.
- The selections provide build-time guarantees for APIs referenced by `mtk_eth_soc.c` and `mtk_eth_path.c`, such as phylink, page pool, DIM, regmap, and generic allocator calls.

## Risks

- `NET_MEDIATEK_SOC_WED` defaults on with `NET_MEDIATEK_SOC != n`, so WED code can be built automatically for MediaTek compile-test configurations even when the user did not explicitly pick it.
- The always-true `NET_DSA || !NET_DSA` dependency is unusual; readers may misinterpret it as an actual DSA requirement.
- Missing or incorrect `select` entries would surface as compile failures in the main driver because it directly uses the selected subsystems.
- Vendor visibility excludes generic non-compile-test architectures unless one of the listed architecture/SoC symbols is set.

## Test/Build Signals

- `CONFIG_NET_MEDIATEK_SOC=y/m` should produce `mtk_eth.o` and compile the Gigabit Ethernet driver with its selected dependencies.
- `CONFIG_NET_MEDIATEK_SOC_WED=y` should add WED support objects according to the Makefile.
- `CONFIG_NET_MEDIATEK_STAR_EMAC=y/m` should compile the STAR EMAC driver separately.
- `COMPILE_TEST=y` should allow build coverage outside native MediaTek/Airoha targets.
