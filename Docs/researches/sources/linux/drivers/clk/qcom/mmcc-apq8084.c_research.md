# Research: sources/linux/drivers/clk/qcom/mmcc-apq8084.c

## Purpose
This file implements the Qualcomm Multimedia Clock Controller driver for APQ8084. It describes the MMSS clock tree, reset lines, and power domains used by display, camera, video, VPU, OCMEM, and GPU blocks, then registers that description with the common Qualcomm clock framework through a platform driver bound to `qcom,mmcc-apq8084`.

## Important APIs and data structures
- `struct clk_pll mmpll0..mmpll4` model multimedia PLLs, with `mmpll0_vote` and `mmpll1_vote` exposing vote-controlled enable paths used as parents by downstream clocks.
- `struct parent_map`, `struct clk_parent_data`, and many `struct freq_tbl` arrays define mux encodings and legal rates for RCG2 generators such as `mmss_axi_clk_src`, `mdp_clk_src`, `gfx3d_clk_src`, `vcodec0_clk_src`, and camera/display byte or pixel sources.
- `struct clk_rcg2` instances represent rate-configurable roots; `struct clk_branch` instances gate those roots out to individual hardware consumers.
- `struct gdsc` instances (`venus0_gdsc`, `mdss_gdsc`, `camss_*`, `oxili*`) describe collapsible multimedia power domains.
- `mmcc_apq8084_clocks[]`, `mmcc_apq8084_resets[]`, and `mmcc_apq8084_gdscs[]` are the exported inventories consumed by `struct qcom_cc_desc mmcc_apq8084_desc`.
- Probe-time programming uses `qcom_cc_probe()` and `clk_pll_configure_sr_hpm_lp()` from the Qualcomm clock helpers.

## Control flow
1. File-scope static initializers define PLLs, parent relationships, rate tables, RCG2 sources, branch gates, reset lines, and GDSCs.
2. `mmcc_apq8084_desc` packages those tables with `mmcc_apq8084_regmap_config`.
3. Device-tree matching selects this driver through `mmcc_apq8084_match_table`.
4. `mmcc_apq8084_probe()` calls `qcom_cc_probe()` to map registers, register clocks/resets/GDSCs, and publish providers.
5. After probe succeeds, it fetches the controller regmap with `dev_get_regmap()` and explicitly configures `mmpll1` and `mmpll3` using baked-in `pll_config` values.
6. The module is registered via `module_platform_driver(mmcc_apq8084_driver)`.

## Dependencies
- Linux clock framework types and ops from `linux/clk-provider.h` plus Qualcomm helpers from `common.h`, `clk-regmap.h`, `clk-pll.h`, `clk-rcg.h`, `clk-branch.h`, `reset.h`, and `gdsc.h`.
- Device-tree ABI constants from `dt-bindings/clock/qcom,mmcc-apq8084.h` and `dt-bindings/reset/qcom,mmcc-apq8084.h`.
- Regmap infrastructure for MMIO access and shared register programming.
- External clock providers named through `fw_name` entries such as `xo`, `mmss_gpll0_vote`, `gpll1_vote`, `hdmipll`, `dsi*pll`, and EDP-related clocks.

## Integration points
- Registers the MMCC as a clock/reset/power-domain provider for APQ8084 multimedia consumers.
- Couples display, camera, video codec, VPU, and GPU subsystems to shared PLL and bus roots, so many downstream drivers depend on correct parent/rate data here.
- GDSC definitions integrate with generic power-domain handling for `venus0`, `mdss`, camera blocks, and `oxili`.
- Reset map indices must stay aligned with the DT binding headers used by client drivers.

## Risks
- The file is heavily table-driven; a wrong register offset, parent map encoding, or frequency table entry can silently misclock hardware.
- Several clocks depend on external providers (`hdmipll`, DSI PLLs, GPLLs, EDP clocks); missing or renamed providers can break parent resolution at runtime.
- Probe assumes `qcom_cc_probe()` leaves a regmap retrievable by `dev_get_regmap()`. If that contract changes, post-probe PLL configuration would fail implicitly.
- PLL setup is partially hard-coded in probe for only `mmpll1` and `mmpll3`; behavior changes in firmware or bootloader initialization could interact badly with those assumptions.
- Shared multimedia roots feed many branches, so rate changes may have broad collateral effects if clients misuse `CLK_SET_RATE_PARENT`.

## Test/build signals
- The file is a loadable platform driver with `MODULE_DEVICE_TABLE`, `MODULE_DESCRIPTION`, `MODULE_LICENSE`, and `MODULE_ALIAS` metadata, so it is intended for standard kernel build integration.
- Compile-time signals are the large designated-initializer tables, enum-indexed clock arrays, and binding-header indices; mismatches would usually surface as build errors or warnings.
- Runtime success is mainly indicated by successful `qcom_cc_probe()` registration and by consumers being able to acquire APQ8084 MMCC clocks, resets, and GDSCs.
- There are no file-local self-tests; validation is integration-oriented through probe, DT matching, and subsystem bring-up.
