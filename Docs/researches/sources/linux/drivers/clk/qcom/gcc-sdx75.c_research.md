# Research: sources/linux/drivers/clk/qcom/gcc-sdx75.c

## Purpose
This file implements the Qualcomm Global Clock Controller driver for the SDX75 platform. It captures a larger modem-oriented clock topology than SDX65, including EMAC, multiple PCIe instances, QUPv3, SDCC, and USB resources, and publishes those resources through the Qualcomm common clock-controller framework.

## Important APIs and Data Structures
- Multiple `struct clk_alpha_pll` roots (`gpll0`, `gpll4`, `gpll5`, `gpll6`, `gpll8`) and `gpll0_out_even` feed most programmable consumers.
- Parent-selection infrastructure is richer than SDX65: the file uses `struct parent_map` plus `struct clk_parent_data` indexed by device-tree inputs for TCXO, sleep clock, EMAC SGMII clocks, PCIe pipe clocks, and USB pipe clocks.
- `struct clk_regmap_mux` and `struct clk_regmap_phy_mux` objects expose special muxes for EMAC SGMII receive/transmit clocks and several PCIe pipe-clock paths where the parent is an external PHY clock.
- Dozens of `struct clk_rcg2` objects generate rates for EMAC EEE/PTP/RGMII, GP clocks, PCIe PHY helper clocks, QUPv3 serial engines, SDCC, and USB.
- `struct clk_branch` gates provide the externally visible clocks for EMAC0/1, three PCIe domains plus two auxiliary PCIe instances, QUPv3 wrap0, storage, and USB.
- Ten `struct gdsc` definitions model EMAC, PCIe, PCIe PHY, USB30, and USB3 PHY power domains; most use `RETAIN_FF_ENABLE` and custom wait values.
- `static const struct clk_rcg_dfs_data gcc_dfs_clocks[]` registers selected QUPv3 sources for dynamic frequency scaling support.
- `gcc_sdx75_desc` aggregates the clock array, resets, GDSCs, and regmap parameters for the shared registration path.

## Control Flow
Like other Qualcomm GCC drivers, almost all behavior is encoded as static tables. Boot-time execution starts when `gcc_sdx75_init()` registers the platform driver and a matching `qcom,sdx75-gcc` device appears. `gcc_sdx75_probe()` maps the register space through `qcom_cc_map()`, registers DFS-capable RCGR clocks with `qcom_cc_register_rcg_dfs()`, forces two PCIe link-support clocks on with `qcom_branch_set_clk_en()`, and then calls `qcom_cc_really_probe()` to publish the controller. Once registered, consumers resolve clock IDs, reset IDs, and GDSCs via the framework rather than touching the driver directly.

## Dependencies
- Linux platform-driver, regmap, and common clock infrastructure.
- Qualcomm clock helper headers for PLLs, branches, RCGs, regmap muxes, PHY muxes, GDSCs, and resets.
- Device-tree IDs from `<dt-bindings/clock/qcom,sdx75-gcc.h>`.
- Shared Qualcomm CC runtime helpers such as `qcom_cc_map()`, `qcom_cc_register_rcg_dfs()`, and `qcom_cc_really_probe()`.

## Integration Points
- Device-tree binding uses the `qcom,sdx75-gcc` compatible and indexed parent inputs such as TCXO, sleep clock, EMAC SGMII clocks, PCIe pipe clocks, and USB pipe clocks.
- Kernel consumers integrate through exported clock IDs for EMAC datapaths, PCIe controllers, QUPv3 serial engines, SD/MMC controllers, and USB3.
- Reset integration covers EMAC blocks, PCIe controller and PHY slices, QUSB2PHY, USB3 PHY, and eMMC.
- The DFS registration path specifically integrates QUPv3 serial-engine clock sources with shared dynamic-frequency logic.
- Power-domain consumers integrate with ten GDSCs covering EMAC, PCIe controller/PHY domains, and USB.

## Risks
- This driver relies heavily on external parent clocks provided by PHY or MAC blocks. If the device tree omits or misindexes those inputs, mux-based branches such as EMAC SGMII or PCIe pipe clocks can register but fail functionally.
- The file exposes several closely related PCIe domains and resets. A mismatch between clock/reset IDs and hardware instance numbering would be hard to diagnose because the definitions are repetitive and static.
- DFS registration is a required early probe step; if any listed RCGR definition is malformed, probe fails before the controller is registered at all.
- GDSC definitions carry retention and wait-timing parameters. Incorrect values can cause power-collapse sequencing issues that only appear under suspend/resume or high-load peripheral transitions.
- Always-on PCIe link clocks are programmed unconditionally in probe, so a wrong offset would create subtle boot-time side effects outside the requesting consumer path.

## Test and Build Signals
- Build-time signals include successful compilation of the large static clock table and alignment between the enum IDs in `qcom,sdx75-gcc.h` and the `gcc_sdx75_clocks`/reset arrays.
- Probe-time signals are successful regmap mapping, successful `qcom_cc_register_rcg_dfs()` registration for the QUPv3 RCGR set, and successful completion of `qcom_cc_really_probe()`.
- Runtime signals include functional EMAC link clocks, operational PCIe controllers and PHYs across all instances, working QUPv3 serial engines, SD/MMC bring-up, and USB3 enumeration without clock-halt or power-domain sequencing errors.
