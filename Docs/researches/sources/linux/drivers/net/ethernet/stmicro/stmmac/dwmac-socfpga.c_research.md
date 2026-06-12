# Research: sources/linux/drivers/net/ethernet/stmicro/stmmac/dwmac-socfpga.c

## Purpose
This file is the Intel/Altera SoCFPGA DWMAC glue layer. It programs system-manager PHY mode fields, handles resets around mode changes, supports optional EMAC splitter and GMII-to-SGMII adapter blocks, creates a Lynx PCS over an MMIO-backed MDIO regmap, and adds Agilex5-specific XGMAC features including TSO/TBS and cross-timestamping.

## Important APIs/data structures
`struct socfpga_dwmac_ops` provides per-generation `set_phy_mode` and `setup_plat_dat` callbacks. `struct socfpga_dwmac` stores sysmgr offsets, reset controls, optional splitter/TSE PCS/SGMII adapter bases, PTP reference clock flag, platform data, and ops. Important functions include `socfpga_dwmac_parse_data()`, `socfpga_gen5_set_phy_mode()`, `socfpga_gen10_set_phy_mode()`, `socfpga_dwmac_fix_mac_speed()`, PCS init/exit/select helpers, and `smtg_crosststamp()`.

## Control flow
Probe gets match ops, stmmac resources, and DT data, allocates private state, gets/deasserts optional OCP reset, parses sysmgr and optional adapter/splitter resources, stores the stmmac reset handle for controlled mode programming, installs stmmac callbacks, lets generation ops tune platform data, and calls `devm_stmmac_pltfr_probe()`. During init, the generation-specific mode setter asserts resets, writes sysmgr mode/PTP/FPGA-interface bits, deasserts resets, and enables the SGMII adapter when needed.

## Dependencies
Dependencies include Altera sysmgr regmap lookup, reset controls, OF address parsing for splitter/converter resources, `mdio-regmap`, Lynx PCS, stmmac PTP/XGMAC helpers, and optional SMTG MDIO timestamp registers. Compatibles cover Gen5, Arria10/Stratix10, and Agilex5.

## Integration points
Stmmac integration uses `bsp_priv`, `fix_mac_speed`, `init`, PCS callbacks, generation-specific core type (`GMAC` or `XGMAC`), `riwt_off`, TSO/TBS flags, internal snapshot number, and cross-timestamp callback. The speed callback updates splitter speed and toggles SGMII adapter state around changes.

## Risks
Mode changes depend on correct reset sequencing and sysmgr offsets from DT. Optional splitter/converter nodes have multiple named resources and can partially exist. Cross-timestamping rejects concurrent external snapshot use and assumes SMTG MDIO reads and XGMAC auxiliary timestamp behavior are reliable. Agilex5 TBS is enabled only for queues 6/7 when enough queues exist.

## Test/build signals
Build requires sysmgr, reset, MDIO regmap, Lynx PCS, XGMAC, PTP, and stmmac platform support. Runtime validation should cover Gen5 and Gen10 mode programming, splitter speed updates at 10/100/1000, SGMII/1000BASEX adapter use, PCS creation, Agilex5 XGMAC features, and cross-timestamp timeout/error paths.
