# Research: sources/linux/drivers/net/ethernet/stmicro/stmmac/dwmac-thead.c

## Purpose
This file is the T-HEAD TH1520 DWMAC platform glue driver. It programs TH1520 APB glue registers for PHY interface selection, TX clock direction, RGMII clock division, delay controls, and GMAC clock enables before handing the device to the generic stmmac platform path.

## Important APIs/Data Structures
`struct thead_dwmac` ties `plat_stmmacenet_data` to the mapped APB register block and device pointer. `thead_dwmac_init()` is assigned as the stmmac platform init callback. `thead_set_clk_tx_rate()` is installed as `plat->set_clk_tx_rate` and recalculates the RGMII PLL divider from `plat->stmmac_clk` and the requested link speed.

## Control Flow
Probe obtains stmmac resources and DT configuration, enables the optional-but-important APB clock, allocates private state, maps the second platform resource as GMAC APB registers, installs private data and callbacks, then calls `devm_stmmac_pltfr_probe()`. Init selects MII or RGMII in `GMAC_INTF_CTRL`, sets the TX clock direction, clears RX/TX delay fields to zero, and enables the appropriate clock bits. Speed changes either no-op for MII or program the RGMII clock divider after validating exact divisibility.

## Dependencies
The file depends on OF platform probing, bitfield helpers, clock APIs, stmmac platform helpers, `rgmii_clock()`, and `phy_modes()`. The generic stmmac core supplies MAC/DMA operations, MDIO, NAPI, and PM through `stmmac_pltfr_pm_ops`.

## Integration Points
The OF compatible is `thead,th1520-gmac`. The APB register resource is separate from the standard MAC resource that stmmac uses. `plat->init` and `plat->set_clk_tx_rate` integrate SoC clock/interface programming with stmmac open and link-adjust paths.

## Risks
Unsupported PHY modes fail init/probe. Old device trees may omit the APB clock; the driver warns and continues, but speed-change register access may be unsafe if the clock is actually required. The RGMII divider path requires an exact parent-rate multiple; marginal clock tree changes can make otherwise valid link speeds fail.

## Test/Build Signals
Build signal is successful compilation with TH1520 DWMAC and stmmac platform support. Runtime signals include probe with APB resource mapping, correct MII/RGMII register values, stable 10/100/1000 RGMII speed transitions, warning-only behavior on legacy missing APB clock, and normal stmmac traffic after interface open.
