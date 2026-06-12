# Research: sources/linux/drivers/clk/qcom/mmcc-sdm660.c

## Purpose
This driver models the Multimedia Clock Controller (MMCC) for Qualcomm SDM660 and the closely related SDM630. It defines the register-backed clock tree for camera, display, video, bus, and multimedia power domains, then registers that tree with the common Qualcomm clock-controller framework so device-tree consumers can request clocks, resets, and GDSCs by binding ID.

## Important APIs/Data Structures
- `struct clk_alpha_pll` and `struct alpha_pll_config` describe MM PLL blocks such as `mmpll3`, `mmpll4`, `mmpll5`, `mmpll7`, `mmpll8`, and `mmpll10`; probe-time calls to `clk_alpha_pll_configure()` push those rate/control settings into hardware.
- `struct clk_rcg2` plus `struct freq_tbl` model source selectors and rate plans for many multimedia roots such as `mdp_clk_src`, `video_core_clk_src`, `vfe0_clk_src`, `dp_link_clk_src`, `byte0_clk_src`, and camera MCLK sources.
- `struct clk_branch` gates downstream consumers after source selection; the file contains a large branch inventory for CAMSS, MDSS, Venus/video, AXI/AHB, and DisplayPort paths.
- `struct gdsc` instances in `mmcc_sdm660_gdscs[]` represent power domains for Venus, MDSS, and camera blocks.
- `struct qcom_reset_map mmcc_660_resets[]` exposes block reset lines for MDSS and CAMSS microcontroller logic.
- `struct qcom_cc_desc mmcc_660_desc` is the central descriptor passed into the Qualcomm CC helpers; it bundles the regmap config, clock array, resets, and GDSCs.

## Control Flow
- File initialization is declarative: parent maps, PLLs, RCGs, branches, reset descriptors, and GDSCs are all defined as static data.
- Device binding happens through `mmcc_660_match_table[]`, which distinguishes `qcom,mmcc-sdm660` from `qcom,mmcc-sdm630`. The SDM630 match stores a non-NULL `.data` payload used as a variant flag.
- `mmcc_660_probe()` is the operative entry point. It:
  1. checks `device_get_match_data()` to decide whether the compatible is SDM630,
  2. maps the controller registers with `qcom_cc_map()`,
  3. conditionally calls `sdm630_clock_override()` to remove the second DSI/byte clock path from the exported clock table,
  4. programs the APSS-controlled PLLs with `clk_alpha_pll_configure()`,
  5. finishes registration through `qcom_cc_really_probe()`.
- `sdm630_clock_override()` mutates `mmcc_660_desc.clks[]` in place, setting the second DSI-related entries to `NULL` so the SDM630 variant does not advertise unsupported clocks.
- `module_platform_driver(mmcc_660_driver)` connects the probe path to Linux platform-driver registration.

## Dependencies
- Linux clock framework headers such as `linux/clk-provider.h`, `linux/regmap.h`, and the Qualcomm internal helpers `clk-alpha-pll.h`, `clk-rcg.h`, `clk-branch.h`, `clk-regmap-divider.h`, `gdsc.h`, `reset.h`, and `common.h`.
- Device-tree binding constants from `dt-bindings/clock/qcom,mmcc-sdm660.h` define the exported clock IDs and therefore the order expected in `mmcc_660_clocks[]`.
- Qualcomm CC helper APIs, especially `qcom_cc_map()` and `qcom_cc_really_probe()`, provide the standard registration path instead of custom probe logic.

## Integration Points
- Camera, display, and video drivers consume this provider through DT clock/reset/GDSC phandles that match the IDs in the binding header.
- The DisplayPort and DSI portions integrate external parents such as DSI PLL byte clocks, DSI PLL outputs, and DP PHY PLL clocks through parent maps and `clk_parent_data`.
- Power-domain control is integrated via the GDSC array, letting multimedia client drivers coordinate clock gating with block power collapse.
- The SDM630 variant handling is integrated via OF match data rather than a separate driver file, so one source supports both SoCs.

## Risks
- `sdm630_clock_override()` mutates the global `mmcc_660_desc` table rather than building a per-device descriptor. That is acceptable for the normal single-controller deployment model, but it would be fragile if multiple variant instances were ever instantiated in one kernel.
- The file is heavily table-driven and large; misordered clock IDs or parent-map entries would not be obvious at compile time but would break runtime clock lookup or rate selection.
- PLL programming is hard-coded in the driver. If board firmware or downstream boot stages expect different PLL states, probe-time reconfiguration can create subtle integration failures.
- Unsupported or missing external parents from DT would surface as unusable derived multimedia clocks rather than local build errors.

## Test/Build Signals
- Build-time signals are strong: the file is a normal kernel platform driver with `MODULE_DEVICE_TABLE(of, ...)`, `module_platform_driver(...)`, and compile-time use of dt-binding constants.
- There are no selftests or explicit runtime assertions in the file; validation mostly comes from successful probe, regmap mapping, and downstream clock consumers operating correctly.
- The presence of separate SDM660 and SDM630 compatibles is a useful integration signal: both variants rely on the same build artifact, with runtime behavior adjusted by the match data path.
