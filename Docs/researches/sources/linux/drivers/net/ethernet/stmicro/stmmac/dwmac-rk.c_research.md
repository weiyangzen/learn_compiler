# Research: sources/linux/drivers/net/ethernet/stmicro/stmmac/dwmac-rk.c

## Purpose
This is the Rockchip DWMAC glue layer covering many RK and RV SoCs. It translates each compatible into GRF/PHP-GRF register fields, clock-routing masks, PHY mode support, delay programming, integrated PHY power sequencing, regulator handling, runtime PM, and link-speed clock updates for the shared stmmac core.

## Important APIs/data structures
`struct rk_gmac_ops` is the per-SoC capability table: optional init, RGMII/RMII mode writers, speed callback, integrated PHY hooks, GRF register offsets/masks, clock field masks, PHP-GRF placement, supported interfaces, and valid MAC base addresses. `struct rk_priv_data` stores selected interface, MAC id, regulator, clocks, reset, delays, regmaps, and resolved masks. Shared helpers include `rk_encode_wm16()`, `rk_gmac_setup()`, `rk_gmac_clk_init()`, `gmac_clk_enable()`, `rk_gmac_powerup()`, `rk_gmac_powerdown()`, and `rk_set_clk_tx_rate()`.

## Control flow
`rk_gmac_probe()` selects match data, obtains stmmac resources and DT data, normalizes core type/FIFO sizes for non-GMAC4 devices, installs stmmac callbacks, builds private state through `rk_gmac_setup()`, initializes clocks, and calls `devm_stmmac_pltfr_probe()`. At stmmac init, `rk_gmac_powerup()` checks interface support, enables clocks, writes GRF interface and RMII mode selectors, applies RGMII/RMII delay/mode callbacks, enables the PHY regulator, gets runtime PM, and powers integrated PHYs. Exit and suspend reverse that sequence unless WoL keeps the PHY up.

## Dependencies
The driver depends on `rockchip,grf`, sometimes `rockchip,php-grf`, a `phy` regulator, clock names (`aclk_mac`, `pclk_mac`, `mac_clk_tx`, `clk_mac_speed`, plus RMII clocks), optional integrated PHY reset and clock, runtime PM, and stmmac DT parsing. It supports compatibles from `rockchip,px30-gmac` through `rk3588` and `rv1126`.

## Integration points
Stmmac integration uses `get_interfaces`, `set_clk_tx_rate`, `init`, `exit`, `suspend`, `resume`, and `bsp_priv`. Link-speed changes update CRU/GRF divisors or `clk_mac_speed`. The supported-interface bitmap is derived from per-SoC ops, limiting phylink modes exposed by stmmac.

## Risks
This file has high table-driven complexity: a wrong register offset, write-mask field, base-address id mapping, or PHP-GRF placement can break only one SoC variant. Legacy DT properties `clock_in_out`, `tx_delay`, and `rx_delay` have defaults that may hide missing board data. Integrated PHY sequencing uses reset/regmap delays and must remain balanced with `clk_put()`/`reset_control_put()`. `clk_prepare_enable(NULL)` behavior is relied upon for optional PHY clocks.

## Test/build signals
Build requires regulator, clock, syscon/regmap, reset, runtime PM, and stmmac platform support. Runtime validation should cover each compatible group, RGMII and RMII link modes, clock input/output routing, speed changes at 10/100/1000, integrated PHY power cycle, WoL suspend behavior, and error paths for missing GRF/PHP-GRF/regulator resources.
