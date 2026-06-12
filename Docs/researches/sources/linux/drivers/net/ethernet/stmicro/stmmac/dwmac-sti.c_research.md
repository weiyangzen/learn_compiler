# Research: sources/linux/drivers/net/ethernet/stmicro/stmmac/dwmac-sti.c

## Purpose
This file is the STMicroelectronics STiH4xx DWMAC glue layer. It selects GMAC PHY interface mode in syscon registers, manages the STi Ethernet clock, and retimes TX clock source selection based on PHY interface, link speed, and board clock source properties.

## Important APIs/data structures
`struct sti_dwmac` stores interface, external PHY clock flag, retime source, clock, syscon register offsets, regmap, enable flag, current speed, and retime callback. `struct sti_dwmac_of_data` supplies the retime callback. Key functions are `stih4xx_fix_retime_src()`, `sti_set_phy_intf_sel()`, `sti_dwmac_parse_data()`, `sti_dwmac_init()`, `sti_dwmac_exit()`, and `sti_dwmac_probe()`.

## Control flow
Probe loads OF match data, gets stmmac resources and DT data, allocates private state, parses syscon and clock properties, stores the retime callback, installs stmmac callbacks (`set_phy_intf_sel`, `fix_mac_speed`, `init`, `exit`), and calls `devm_stmmac_pltfr_probe()`. PHY interface selection writes enable bits, interface selector bits, ENMII state, and invokes retiming. Link-speed changes call the same retime function.

## Dependencies
Dependencies are `st,syscon` with control-register argument, optional `sti-clkconf` resource, `sti-ethclk`, `st,gmac_en`, `st,ext-phyclk`, optional `st,tx-retime-src`, and stmmac platform helpers. Binding match is `st,stih407-dwmac`.

## Integration points
Stmmac integration uses private callbacks for PHY selector and speed fixes, plus init/exit clock management. The retime callback uses `rgmii_clock()` for speed-derived clock rates and updates syscon retime source bits.

## Risks
Unsupported PHY selectors are coerced to GMII/MII rather than failing in `sti_set_phy_intf_sel()`. `clk_prepare_enable()` and `clk_set_rate()` may receive a NULL clock if no `sti-ethclk` exists; platform behavior must tolerate that. Retime source selection depends on board properties and speed, so wrong DT can break 100/1000 Mbps timing.

## Test/build signals
Build requires clock, syscon/regmap, and stmmac platform support. Runtime validation should cover MII, RMII, GMII/RGMII speed changes, `st,ext-phyclk`, both accepted `st,tx-retime-src` strings, and suspend/resume clock lifecycle.
