# Research: sources/linux/drivers/net/ethernet/stmicro/stmmac/dwmac-sunxi.c

## Purpose
This file is the older Allwinner sun7i A20 GMAC glue layer for stmmac. It does not implement a custom MAC or DMA core; instead it prepares clocks, optional PHY power, and platform data so the generic GMAC/DWMAC1000 stmmac path can drive the controller.

## Important APIs/Data Structures
`struct sunxi_priv_data` stores the selected PHY interface, TX clock, optional regulator, and whether the TX clock is currently enabled. `sun7i_gmac_init()` and `sun7i_gmac_exit()` are platform lifecycle callbacks. `sun7i_set_clk_tx_rate()` is assigned to `plat_dat->set_clk_tx_rate` so link-speed changes can adjust the Allwinner TX clock. Probe sets `plat_dat->core_type = DWMAC_CORE_GMAC`, enables TX checksum offload, and fixes FIFO sizes.

## Control Flow
Probe obtains platform resources, parses stmmac DT configuration, allocates the private structure, reads the PHY interface, gets the `allwinner_gmac_tx` clock, resolves the optional `phy` regulator, installs platform callbacks, and calls `devm_stmmac_pltfr_probe()`. Init enables the regulator, then sets and prepares/enables the TX clock according to RGMII/GMII versus MII. Exit disables and unprepares the TX clock and regulator. Link-speed changes in GMII mode disable and reprepare the clock around rate selection.

## Dependencies
The file depends on Linux clock, regulator, OF net, platform device, and stmmac platform helpers. It relies on the common stmmac core for descriptor handling, DMA operations, MAC register programming, MDIO, suspend/resume through `stmmac_pltfr_pm_ops`, and device-managed remove.

## Integration Points
The sole OF compatible is `allwinner,sun7i-a20-gmac`. The `init`, `exit`, and `set_clk_tx_rate` callbacks are consumed by stmmac platform code during device open/close and link adjustment. The TX clock rate constants map GMII/RGMII to 125 MHz and MII to 25 MHz.

## Risks
Clock state is tracked manually through `clk_enabled`, so mismatched prepare/enable transitions can leak a prepared clock or disable one that was only prepared. The speed-change callback only handles `PHY_INTERFACE_MODE_GMII`, leaving other modes to init-time setup. Optional regulator failure with `-EPROBE_DEFER` must propagate to avoid probing before supplies are ready.

## Test/Build Signals
Build signal is successful compilation with the sun7i DWMAC platform driver and stmmac core. Runtime signals are probe on A20 DT, correct `allwinner_gmac_tx` rate changes at 10/100/1000 Mbps, regulator enable/disable on interface open/close, link stability after speed changes, and normal stmmac traffic tests using the generic GMAC ops.
