# Research: sources/linux/drivers/net/ethernet/stmicro/stmmac/dwmac-visconti.c

## Purpose
This file is the Toshiba Visconti Ethernet DWMAC glue driver. It initializes Visconti-specific Ethernet control and clock-selection registers, manages the PHY reference clock, configures speed-dependent TX clock selection, enables address-aligned DMA, and delegates the main MAC/DMA work to stmmac.

## Important APIs/Data Structures
`struct visconti_eth` holds the mapped register base, `phy_ref_clk`, and device pointer. `visconti_eth_set_clk_tx_rate()` is the stmmac link-speed callback for RGMII, RMII, and external clock modes. `visconti_eth_init_hw()` selects the PHY interface through `stmmac_get_phy_intf_sel()`, enables clocks, and releases internal reset. Clock setup and teardown are handled by `visconti_eth_clock_probe()` and `visconti_eth_clock_remove()`.

## Control Flow
Probe gets resources, parses stmmac DT platform data, allocates private state, stores `stmmac_res.addr` as the Visconti register base, installs the clock-rate callback, enables `phy_ref_clk`, initializes hardware clock/interface/reset state, sets `plat_dat->dma_cfg->aal = 1`, and calls `stmmac_dvr_probe()`. Remove calls `stmmac_pltfr_remove()` then disables both the PHY reference clock and stmmac clock through the remove helper.

## Dependencies
The file depends on platform probing, OF net parsing, clock APIs, stmmac platform helpers, and `dwmac4.h` constants for shared interface selection definitions. Generic stmmac code supplies MAC operation tables, DMA setup, and network device registration.

## Integration Points
The compatible string is `toshiba,visconti-dwmac`. `plat_dat->set_clk_tx_rate` is called during link updates to switch between RGMII frequency selections, RMII divisors, or external MII/GMII clocks. `stmmac_res.addr` is shared as the register base for both glue setup and stmmac core access.

## Risks
Clock programming is mode- and speed-specific; unsupported speed/mode combinations return errors that can break link changes. The remove helper disables `priv->plat->stmmac_clk` in addition to `phy_ref_clk`, so cleanup ordering must stay compatible with stmmac platform teardown. `visconti_eth_init_hw()` return value is ignored in probe, which risks continuing after an unsupported PHY mode.

## Test/Build Signals
Build signal is compilation with Visconti DWMAC and stmmac support. Runtime signals include probe on `toshiba,visconti-dwmac`, successful `phy_ref_clk` enable, valid RGMII/RMII/MII clock selection at link speeds, DMA operation with AAL set, and clean remove/error-path clock disable.
