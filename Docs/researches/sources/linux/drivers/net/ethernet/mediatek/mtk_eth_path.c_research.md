# Research: sources/linux/drivers/net/ethernet/mediatek/mtk_eth_path.c

## Purpose

`mtk_eth_path.c` is a small path-fabric helper for the MediaTek SoC Ethernet driver. It maps requested MAC/PHY paths, such as GMAC-to-RGMII, GMAC-to-SGMII, GMAC2-to-GEPHY, and GMAC2-to-2.5G PHY, onto SoC-specific mux register writes. The main driver calls this file when phylink MAC configuration changes interface mode.

## Important APIs/Data Structures

- `struct mtk_eth_muxc` describes one mux controller with a debug name, a capability bit, and a `set_path()` function.
- `mtk_eth_path_name()` converts path capability bits into readable debug/error strings.
- Per-mux setters include `set_mux_gdm1_to_gmac1_esw()`, `set_mux_gmac2_gmac0_to_gephy()`, `set_mux_u3_gmac2_to_qphy()`, `set_mux_gmac2_to_2p5gphy()`, `set_mux_gmac1_gmac2_to_sgmii_rgmii()`, and `set_mux_gmac12_to_gephy_sgmii()`.
- `mtk_eth_muxc[]` is the mux dispatch table. Each entry is guarded by an SoC capability bit before its setter is called.
- Public entry points are `mtk_gmac_sgmii_path_setup()`, `mtk_gmac_2p5gphy_path_setup()`, `mtk_gmac_gephy_path_setup()`, and `mtk_gmac_rgmii_path_setup()`.

## Control Flow

A public path setup function chooses a path constant from the MAC ID and requested interface family, then calls `mtk_eth_mux_setup()`. `mtk_eth_mux_setup()` first verifies that the SoC advertises the requested path capability. If the SoC has no mux fabric capability, setup succeeds without register writes. Otherwise, it walks `mtk_eth_muxc[]`; each mux whose capability is present receives the requested path and either updates its register bits or logs that the path does not apply to that mux. Register programming is done with `mtk_m32()`, `regmap_update_bits()`, or `regmap_clear_bits()` against `eth->ethsys` and `eth->infra`.

## Dependencies

The file includes Linux PHY and regmap headers plus `mtk_eth_soc.h`. It depends on `struct mtk_eth`, SoC capability macros such as `MTK_HAS_CAPS()`, path and mux capability constants, GMAC ID constants, register definitions for `ETHSYS_SYSCFG0`, `INFRA_MISC2`, `USB_PHY_SWITCH_REG`, and `TOP_MISC_NETSYS_PCS_MUX`, and helper functions such as `mtk_m32()` and `mtk_is_netsys_v3_or_greater()`.

## Integration Points

- `mtk_mac_config()` in the main MediaTek driver calls these setup functions when phylink selects RGMII/TRGMII/MII, SGMII/802.3z, GMII/GEPHY, or internal 2.5G PHY modes.
- Kbuild always links this file into `mtk_eth.o` with `mtk_eth_soc.o`, so the functions are available internally to the driver.
- Device-tree-selected SoC data controls behavior indirectly through `eth->soc->caps`; unsupported paths return `-EINVAL`.
- The functions program shared `ethsys` and `infra` regmaps, so they integrate with syscon phandles obtained during probe.

## Risks

- Path constants and mux capability bits must match the SoC data exactly; an incorrect capability can skip required writes or write registers on unsupported hardware.
- Some setters intentionally ignore unrelated paths and return success, so a missing mux update may only be visible through debug logs unless the top-level path capability check fails.
- `set_mux_gmac1_gmac2_to_sgmii_rgmii()` reads current `ETHSYS_SYSCFG0` state before clearing SGMII bits for RGMII; stale or unexpected state can prevent an update.
- Register writes touch shared mux fabric, so changing one MAC path can affect another MAC if masks are wrong.
- The 2.5G PHY path requires two separate regmap operations and propagates errors; partial success before the second failure can leave hardware in a mixed state.

## Test/Build Signals

- Compile coverage requires `CONFIG_NET_MEDIATEK_SOC` because this file is part of `mtk_eth.o`.
- Runtime validation should exercise phylink mode changes for RGMII, SGMII/1000BASE-X/2500BASE-X, GMII/GEPHY, and internal 2.5G PHY on SoCs advertising the corresponding capabilities.
- Unsupported MAC/path combinations should return `-EINVAL` from the public helpers and log that the path is not supported.
- Debug logs from `dev_dbg()` identify which mux entries updated for a requested path.
