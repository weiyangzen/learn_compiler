# Research: sources/linux/drivers/net/ethernet/stmicro/stmmac/dwmac-lpc18xx.c

## Purpose
This small glue driver supports NXP LPC18xx/LPC43xx Ethernet by selecting the DWMAC PHY interface mode in the LPC CREG syscon and then delegating to the stmmac core.

## Important APIs/data structures
The only platform-specific callback is `lpc18xx_set_phy_intf_sel()`, which receives the stmmac PHY interface selector and writes it into `LPC18XX_CREG_CREG6`. It accepts `PHY_INTF_SEL_GMII_MII` and `PHY_INTF_SEL_RMII`. The syscon regmap itself is used as `plat_dat->bsp_priv`.

## Control flow
`lpc18xx_dwmac_probe()` gets platform resources, parses stmmac DT configuration, forces `DWMAC_CORE_GMAC`, looks up the global `nxp,lpc1850-creg` syscon, installs `bsp_priv` and `set_phy_intf_sel`, and calls `stmmac_dvr_probe()`.

## Dependencies
Dependencies are platform DT resources, `devm_stmmac_probe_config_dt()`, syscon lookup by compatible string, regmap update APIs, and the stmmac platform remove/PM helpers. Binding match is `nxp,lpc1850-dwmac`.

## Integration points
The generic stmmac core calls `set_phy_intf_sel` when applying the selected PHY mode. Removal and PM use `stmmac_pltfr_remove` and `stmmac_pltfr_pm_ops`.

## Risks
The syscon lookup is by compatible rather than phandle, so systems with multiple matching syscon instances would rely on global lookup behavior. Unsupported selectors fail with `-EINVAL`. Register update return values are not propagated from `regmap_update_bits()`.

## Test/build signals
Build requires MFD syscon/regmap and stmmac platform support. Runtime validation should check MII and RMII DT modes, CREG6 field updates, probe failure when syscon is absent, and normal suspend/resume through stmmac platform PM.
