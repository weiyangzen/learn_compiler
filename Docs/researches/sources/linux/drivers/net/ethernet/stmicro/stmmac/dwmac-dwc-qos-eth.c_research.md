# Research: sources/linux/drivers/net/ethernet/stmicro/stmmac/dwmac-dwc-qos-eth.c

## Purpose
This file implements glue for Synopsys DWC Ethernet QoS v4.10 and related Tegra186/Tesla FSD EQOS integrations around the STMMAC core.

## Important APIs/Data Structures
`struct tegra_eqos` stores Tegra-specific register, reset, and PHY reset GPIO state. `struct dwc_eth_dwmac_data` selects per-compatible probe/remove hooks and the STMMAC clock name. Key callbacks are `dwc_eth_dwmac_config_dt`, `dwc_qos_probe`, `tegra_eqos_probe`, `tegra_eqos_fix_speed`, `tegra_eqos_remove`, `dwc_eth_dwmac_probe`, and `dwc_eth_dwmac_remove`.

## Control Flow
Probe manually gathers IRQ and MMIO resources, parses common STMMAC DT data, enables all clocks, selects the STMMAC clock by compatible data, runs an optional subdriver probe, applies DWC QoS AXI/core defaults, and calls `stmmac_dvr_probe`. Tegra probing controls the external PHY reset GPIO, resets the EQOS block, disables redundant MDIO reset, and installs a speed-change calibration callback. Removal calls `stmmac_dvr_remove` and optional subdriver cleanup.

## Dependencies
The file depends on platform/OF resources, clocks, reset controls, GPIO descriptors, MMIO polling, STMMAC platform/common helpers, and DWMAC4 register definitions.

## Integration Points
Compatible strings are `snps,dwc-qos-ethernet-4.10`, `nvidia,tegra186-eqos`, and `tesla,fsd-ethqos`. The glue fills `plat_stmmacenet_data` fields such as AXI limits, GMAC4 core type, TSO flag, PMT support, TX clock callbacks, SPH/LPI/WOL flags, and private board data.

## Risks
The code assumes match data is present. Tegra calibration must run with MDIO locked; timeout paths log but continue after cleanup. Clock acquisition uses `devm_clk_bulk_get_all_enabled`, so later common clock callbacks must align with already-enabled clocks. Manual resource setup bypasses some platform helper assumptions because named IRQ handling differs.

## Test/Build Signals
Build with `CONFIG_DWMAC_DWC_QOS_ETH`. Runtime tests should cover all three compatibles, missing/invalid GPIO and reset resources on Tegra, speed changes at 10/100/1000 Mbps, calibration timeout behavior, AXI DT property parsing, suspend/resume through platform PM ops, and fallback cleanup when `stmmac_dvr_probe` fails.
