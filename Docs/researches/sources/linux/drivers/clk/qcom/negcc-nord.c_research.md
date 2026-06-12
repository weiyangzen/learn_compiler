# Research: sources/linux/drivers/clk/qcom/negcc-nord.c

## Purpose
This driver implements the North-East GCC clock controller for the Qualcomm "nord" platform. It exports clocks, resets, and power domains needed for storage and USB-adjacent infrastructure, especially UFS PHY, SDCC4, QUPv3 wrapper 2, USB2, USB3 primary, and USB3 secondary blocks.

## Important APIs/Data Structures
- `struct clk_alpha_pll ne_gcc_gpll0` and `ne_gcc_gpll2`, plus `struct clk_alpha_pll_postdiv ne_gcc_gpll0_out_even`, provide the root GPLL sources used by many downstream clocks.
- Parent topology is encoded through several `parent_map` and `clk_parent_data` arrays, including dedicated maps for fixed sources, sleep clock selections, USB pipe clocks, and GPLL-derived choices.
- `struct clk_regmap_phy_mux` instances such as `ne_gcc_ufs_phy_rx_symbol_0_clk_src` bridge external PHY-generated clocks into the common clock framework.
- `struct clk_regmap_mux` instances such as `ne_gcc_usb3_prim_phy_pipe_clk_src` and `ne_gcc_usb3_sec_phy_pipe_clk_src` select between pipe clocks from USB PHY wrappers and fallback TCXO input.
- `struct clk_rcg2` plus `struct freq_tbl` describe programmable roots for GP clocks, QUP serial engine clocks, SDCC4, UFS PHY paths, USB master clocks, USB mock-UTMI clocks, and PHY auxiliary clocks.
- `struct clk_branch` entries gate fabric, peripheral, USB, and UFS consumer paths after their upstream sources are chosen.
- `struct gdsc *ne_gcc_nord_gdscs[]` registers power domains for UFS memory PHY, UFS PHY, USB20 primary, USB31 primary/secondary, and both USB3 PHY blocks.
- `struct qcom_cc_driver_data ne_gcc_nord_driver_data` adds DFS support (`dfs_rcgs`) and a `clk_regs_configure` callback on top of the normal `qcom_cc_desc`.

## Control Flow
- Most of the file is static clock-topology data: PLL definitions, source tables, branch gates, GDSCs, and reset maps.
- Probe is intentionally thin. `ne_gcc_nord_probe()` delegates the entire bring-up sequence to `qcom_cc_probe(pdev, &ne_gcc_nord_desc)`.
- The descriptor’s `driver_data` causes framework-level hooks to run during probe:
  - `ne_gcc_nord_dfs_clocks[]` marks selected QUPv3 wrapper source clocks as DFS-capable RCGs.
  - `clk_nord_regs_configure()` forces memory-core retention for `ne_gcc_ufs_phy_ice_core_clk` and `ne_gcc_ufs_phy_axi_clk` through `qcom_branch_set_force_mem_core()`.
- OF matching is simple: `ne_gcc_nord_match_table[]` accepts `qcom,nord-negcc`, and `module_platform_driver(ne_gcc_nord_driver)` registers the provider.

## Dependencies
- Standard clock-controller infrastructure from `linux/clk-provider.h`, `linux/platform_device.h`, and `linux/regmap.h`.
- Qualcomm-specific helpers from `clk-alpha-pll.h`, `clk-pll.h`, `clk-rcg.h`, `clk-branch.h`, `clk-regmap-mux.h`, `clk-regmap-phy-mux.h`, `gdsc.h`, `reset.h`, and `common.h`.
- Device-tree clock IDs from `dt-bindings/clock/qcom,nord-negcc.h` define the exported indices in `ne_gcc_nord_clocks[]`.
- The probe path depends on `qcom_cc_probe()` understanding the optional DFS/configure hooks carried in `struct qcom_cc_driver_data`.

## Integration Points
- UFS integration is explicit: the driver imports PHY symbol clocks as parent inputs, exposes UFS PHY support clocks, and keeps key UFS branches’ memory-core bits forced on.
- USB integration is equally direct: USB pipe clocks arrive from wrapper-supplied external parents, while this controller provides master, sleep, mock-UTMI, and PHY auxiliary/com auxiliary clocks back to USB consumers.
- Serial and SD-card integration is present through the QUPv3 wrapper 2 serial-engine clocks and `ne_gcc_sdcc4_apps_clk`.
- GDSCs tie the clock controller into runtime power management for UFS and USB-related hardware blocks.

## Risks
- The driver depends on several external PHY/wrapper clocks being described correctly in DT. If those parents are absent or miswired, the exported pipe/symbol clocks can register but remain unusable.
- `clk_nord_regs_configure()` hard-codes force-mem-core behavior for two UFS clocks. That improves retention safety, but it is also a policy decision buried in the clock driver and could surprise power-management tuning.
- DFS-capable QUP source clocks are registered through side-channel metadata in `driver_data`; regressions in framework support for DFS hooks would affect these clocks without any change to the local clock tables.
- As with most Qualcomm CC files, the large binding-indexed clock array makes ordering mistakes high impact and hard to catch statically.

## Test/Build Signals
- The file builds as a conventional OF-backed platform driver with module metadata and a single `qcom,nord-negcc` compatible.
- The descriptor includes clocks, resets, GDSCs, DFS RCG metadata, and a register-configuration callback, which is a signal that this driver exercises more of the shared Qualcomm CC framework than a minimal clock provider.
- No unit tests or runtime self-checks are present locally; success is inferred from clean probe, correct registration through `qcom_cc_probe()`, and working UFS/USB/QUP consumers.
