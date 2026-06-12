# Research: sources/linux/drivers/net/ethernet/stmicro/stmmac/dwmac-nuvoton.c

## Purpose
This file is the Nuvoton MA35D1 DWMAC glue layer. It selects the MAC instance syscon register, configures RMII or RGMII mode, maps optional internal TX/RX delay properties to 4-bit fields, and then starts the stmmac platform driver.

## Important APIs/data structures
`struct nvt_priv_data` stores the device, syscon regmap, and MAC id supplied by the `nuvoton,sys` phandle argument. `nvt_gmac_get_delay()` validates `*-internal-delay-ps` properties up to 2000 ps and maps them to a 0..15 register value. `nvt_set_phy_intf_sel()` writes mode and delay bits.

## Control flow
`nvt_gmac_probe()` obtains stmmac resources and DT platform data, allocates private state, looks up `nuvoton,sys` with one argument, validates MAC id 0 or 1, attaches `bsp_priv` and `set_phy_intf_sel`, and calls `stmmac_pltfr_probe()`.

## Dependencies
Dependencies are stmmac platform resources, generic DT stmmac parsing, a syscon phandle named `nuvoton,sys`, regmap APIs, and OF property parsing. Binding match is `nuvoton,ma35d1-dwmac`.

## Integration points
The stmmac core calls `nvt_set_phy_intf_sel()` with a generic PHY interface selector. The glue chooses `NVT_REG_SYS_GMAC0MISCR` or `NVT_REG_SYS_GMAC1MISCR` from the parsed MAC id.

## Risks
Only RGMII and RMII selectors are accepted. Delay values above 2000 ps fail, and non-exact delay values are truncated by integer division except the 2000 ps maximum special case. Register update return values are not checked. A bad syscon argument can target no valid MAC and fails probe.

## Test/build signals
Build requires regmap/syscon and stmmac platform support. Runtime validation should cover MAC ids 0 and 1, RMII selection, RGMII with no delays, RGMII with 0..2000 ps delays, invalid delay rejection, and missing or malformed `nuvoton,sys`.
