# Research: sources/linux/drivers/net/ethernet/stmicro/stmmac/dwmac-starfive.c

## Purpose
This file is the StarFive JH7100/JH7110 DWMAC glue driver. It enables TX/GTX clocks, programs a syscon field for RGMII/RMII mode, applies a JH7100 GTX clock delay-chain value, and configures stmmac DMA cache and low-power clock flags.

## Important APIs/data structures
`struct starfive_dwmac_data` stores an optional `gtxclk_dlychain`. `struct starfive_dwmac` stores device and match data. `starfive_dwmac_set_mode()` parses `starfive,syscon` phandle arguments, converts the stmmac PHY mode to a selector, writes the syscon field, and optionally writes `JH7100_SYSMAIN_REGISTER49_DLYCHAIN`.

## Control flow
Probe gets stmmac resources, parses DT, allocates private state, loads match data, gets and enables `tx` and `gtx` clocks, optionally installs `stmmac_set_clk_tx_rate` unless `starfive,tx-use-rgmii-clk` is present, sets flags/private data/DMA cache enable, programs mode, and calls `stmmac_dvr_probe()`.

## Dependencies
Dependencies include `tx` and `gtx` clocks, `starfive,syscon` with offset/shift arguments, stmmac platform helpers, and device property APIs. Compatibles are `starfive,jh7100-dwmac` and `starfive,jh7110-dwmac`.

## Integration points
Stmmac receives `clk_tx_i`, optional `set_clk_tx_rate`, TX LPI clock capability, `bsp_priv`, and `dma_cfg->dche = true`. The syscon write must happen before core probe so the selected PHY interface is valid.

## Risks
Only RGMII and RMII selectors are accepted. Missing clocks or syscon phandle fail probe. `starfive,tx-use-rgmii-clk` suppresses internal TX clock-rate changes, so board clock topology must match the property. Delay-chain programming is only applied when match data exists.

## Test/build signals
Build requires clocks, syscon/regmap, and stmmac platform support. Runtime validation should cover JH7100 and JH7110, RGMII/RMII modes, external TX clock property behavior, delay-chain register writes, and DMA cache enablement.
