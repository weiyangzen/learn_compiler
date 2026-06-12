# Research: sources/linux/drivers/net/ethernet/stmicro/stmmac/dwmac-intel-plat.c

## Purpose
This file implements the Intel Keem Bay DWMAC platform glue driver. It configures TX and PTP reference clocks before handing the device to STMMAC.

## Important APIs/Data Structures
`struct intel_dwmac` stores the device, optional TX clock, and match-data pointer. `struct intel_dwmac_data` carries target PTP reference clock rate, target TX clock rate, and whether a TX clock must be enabled. The supported match data is `kmb_data`.

## Control Flow
Probe obtains STMMAC resources, parses common DT configuration, allocates private data, fetches match data, enables and optionally rate-adjusts `tx_clk`, optionally adjusts `clk_ptp_ref`, installs TX clock callbacks and private data into `plat_dat`, and calls `stmmac_dvr_probe`. Remove calls `stmmac_pltfr_remove` and disables the TX clock if it was enabled.

## Dependencies
The file depends on platform devices, OF/property matching, clocks, ethtool headers, STMMAC platform/core helpers, and DWMAC4/STMMAC internal headers.

## Integration Points
The compatible string is `intel,keembay-dwmac`. The glue supplies `clk_tx_i`, `set_clk_tx_rate`, and `bsp_priv` to the common STMMAC layer.

## Risks
The code assumes `plat_dat->clk_ptp_ref` is valid when clock-rate adjustment is requested. TX clock enable must be undone on every failure after enable. Unlike `devm_stmmac_pltfr_probe`, this path calls `stmmac_dvr_probe` directly, so remove and error handling must remain paired.

## Test/Build Signals
Build with `CONFIG_DWMAC_INTEL_PLAT`. Runtime tests should cover TX clock missing/failing, TX and PTP clock rate changes, common probe failure after clock enable, remove clock disable, and suspend/resume through `stmmac_pltfr_pm_ops`.
