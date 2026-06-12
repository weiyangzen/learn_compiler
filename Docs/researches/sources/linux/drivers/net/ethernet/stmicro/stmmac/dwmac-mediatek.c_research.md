# Research: sources/linux/drivers/net/ethernet/stmicro/stmmac/dwmac-mediatek.c

## Purpose
This file is the MediaTek DWMAC glue layer for MT2712 and MT8195 GMAC variants. It programs pericfg syscon registers for MII/RMII/RGMII interface selection, internal/external RMII clock routing, TX/RX delay macros, clock inversion, and stmmac platform quirks such as safety features, DMA address width, WoL policy, and TBS queue defaults.

## Important APIs/data structures
`struct mediatek_dwmac_plat_data` stores variant data, delay configuration, clock handles, pericfg regmap, PHY mode, RMII clock flags, and WoL mode. `struct mediatek_dwmac_variant` provides variant callbacks, clock names, delay limits, and DMA width. MT2712 and MT8195 each implement `*_set_interface()`, `*_set_delay()`, and ps/stage conversion helpers. Shared helpers include `mediatek_dwmac_config_dt()`, `mediatek_dwmac_clk_init()`, `mediatek_dwmac_init()`, `mediatek_dwmac_clks_config()`, and `mediatek_dwmac_common_data()`.

## Control flow
`mediatek_dwmac_probe()` allocates private data, loads OF match data, parses MediaTek-specific DT properties, initializes clock descriptors, gets stmmac resources, parses generic stmmac DT data, applies common platform settings, programs interface and delay registers once, enables clocks, and calls `stmmac_dvr_probe()`. On probe failure after clock enable, and on remove, clocks are disabled through `mediatek_dwmac_clks_config(false)`.

## Dependencies
The driver depends on `mediatek,pericfg`, MediaTek-specific delay and RMII properties, variant clock lists, optional `rmii_internal` clock when the MAC provides RMII reference clock, stmmac platform parsing, and Linux regmap/clock APIs. Match compatibles are `mediatek,mt2712-gmac` and `mediatek,mt8195-gmac`.

## Integration points
It integrates with stmmac through `bsp_priv`, `resume`, `clks_config`, safety feature configuration, host DMA width, `riwt_off`, max MTU, WoL flag selection, and per-TX-queue TBS settings. The `resume` callback reprograms interface and delay state after PM transitions.

## Risks
Delay programming mutates stored delays from picoseconds to stage counts and back, so conversion correctness matters. Delay limits are strict and use `< max`, not `<= max`. RMII timing semantics differ depending on whether the reference clock is from MAC or PHY and which pin carries it. `mediatek_dwmac_init()` return is ignored in probe, so a programming error before clock enable may not abort probe.

## Test/build signals
Build requires clock, regmap/syscon, OF, and stmmac platform support. Runtime validation should cover MT2712 and MT8195, MII/RMII/RGMII modes, all RMII clock-source combinations, delay/inversion properties, `mediatek,mac-wol`, suspend/resume reprogramming, and safety feature reporting from the stmmac core.
