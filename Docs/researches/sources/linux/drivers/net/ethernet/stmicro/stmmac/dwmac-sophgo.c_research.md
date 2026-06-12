# Research: sources/linux/drivers/net/ethernet/stmicro/stmmac/dwmac-sophgo.c

## Purpose
This file is the Sophgo DWMAC platform glue driver for SG2042/SG2044. It enables the TX clock, sets stmmac feature flags, and adjusts PHY mode for SoCs with an internal RX delay.

## Important APIs/data structures
`struct sophgo_dwmac_data` currently contains `has_internal_rx_delay`. `sophgo_sg2044_dwmac_init()` gets and enables the `tx` clock, disables SPH, installs `stmmac_set_clk_tx_rate`, and clears multicast filter bins. `sophgo_dwmac_probe()` handles generic resource and DT parsing.

## Control flow
Probe gets stmmac resources, parses DT, calls the common Sophgo init helper, reads match data, optionally converts `phy_interface` through `phy_fix_phy_mode_for_mac_delays(false, true)`, and calls `stmmac_dvr_probe()`.

## Dependencies
Dependencies include a `tx` clock, stmmac platform helpers, device property/match-data APIs, and PHY mode delay helpers. Compatibles are `sophgo,sg2042-dwmac` and `sophgo,sg2044-dwmac`.

## Integration points
Stmmac receives `clk_tx_i`, `set_clk_tx_rate`, SPH-disabled flag, multicast filter bin override, and possibly a corrected PHY interface mode before core probe.

## Risks
The init helper name references SG2044 but is used for both compatibles. If internal RX delay correction yields `PHY_INTERFACE_MODE_NA`, probe fails. Missing `tx` clock fails probe. Clearing multicast filter bins changes filtering capability expectations.

## Test/build signals
Build requires clock and stmmac platform support. Runtime validation should cover SG2042 internal-delay mode correction, SG2044 normal mode, link-speed clock-rate changes, and missing/invalid `tx` clock handling.
