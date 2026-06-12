# Research: sources/linux/drivers/net/ethernet/stmicro/stmmac/dwmac-qcom-ethqos.c

## Purpose
This driver is the Qualcomm ETHQOS glue layer for stmmac. It manages the RGMII/SGMII wrapper registers, RGMII DLL and IO macro programming, link clock rate changes, optional SERDES power/mode control, PTP reference clock rate selection, and SoC-version-specific DWMAC4 register layouts.

## Important APIs/data structures
`struct ethqos_emac_por` stores power-on register values for the RGMII macro. `struct ethqos_emac_driver_data` describes per-compatible POR arrays, loopback quirks, EMAC generation, DMA width, link clock name, DWMAC4 address map, and SGMII loopback needs. `struct qcom_ethqos` is the runtime state. Key callbacks are `ethqos_set_clk_tx_rate()`, `ethqos_fix_mac_speed_rgmii()`, `ethqos_fix_mac_speed_sgmii()`, `ethqos_clks_config()`, SERDES power hooks, `ethqos_mac_finish_serdes()`, and `ethqos_ptp_clk_freq_config()`.

## Control flow
Probe gets resources and stmmac DT data, chooses RGMII or SGMII/2500BASEX callbacks based on PHY mode, maps the `rgmii` resource, loads OF match data, gets the link clock, enables wrapper clocks, gets optional SERDES, sets an initial 1 Gbps link clock, enables loopback/functional clock as needed, fills stmmac platform fields, enables TSO/TBS features, and calls `devm_stmmac_pltfr_probe()`. Runtime link-speed changes call the appropriate fix-speed callback to reprogram DLL, RGMII macro, PCS in-band autonegotiation, or SGMII divider fields.

## Dependencies
The driver depends on the `rgmii` named MMIO resource, link clock (`rgmii` or compatible-specific `phyaux`), optional PHY provider named `serdes`, stmmac platform helpers, DWMAC4 address-map support, and Qualcomm-specific compatibles (`qcs404`, `sa8775p`, `sc8280xp`, `sm8150`).

## Integration points
The stmmac integration includes `clks_config`, `fix_mac_speed`, `mac_finish`, `bsp_priv`, `set_clk_tx_rate`, debug register dump, PTP clock configuration, DWMAC4 address override, PMT, TSO flags, RX-clock-in-LPI flag, host DMA width, SERDES power hooks, and per-queue TBS enablement.

## Risks
RGMII programming is speed-sensitive and uses polling for DLL lock and CK_OUT_EN transitions; timeouts are logged but not always fatal. PHY delay mode affects whether TX phase shift is enabled, so a wrong `phy-mode` can double-apply or omit delay. SGMII/2500BASEX depends on optional SERDES mode setup and loopback workarounds. Version data must match register layout, especially for EMAC >= 3 DWMAC4 addresses.

## Test/build signals
Build requires PHY framework, clocks, stmmac platform, and DWMAC4 support. Runtime testing should cover all supported compatibles, RGMII speeds 10/100/1000, SGMII and 2500BASEX if available, SERDES power cycling, PTP ref clock reporting, suspend/resume clock re-enable, and debug dumps of wrapper registers.
