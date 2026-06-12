# Research: sources/linux/drivers/clk/qcom/gcc-msm8953.c

## Purpose
This file implements the Qualcomm Global Clock Controller driver for the MSM8953 platform. It models the SoC's PLL hierarchy, clock source generators, gate branches, reset lines, and multimedia or USB power domains, then registers the resulting clock controller for device-tree compatible `qcom,gcc-msm8953`. Relative to older GCC drivers, this one also exposes a small `clk_hw` list for fixed-factor helper clocks that are not represented as regmap-backed entries.

## Important APIs/data structures
- PLL topology is centered on `struct clk_alpha_pll` and `struct clk_alpha_pll_postdiv` objects rather than the older `struct clk_pll` type. `gpll0_early`, `gpll2_early`, `gpll3_early`, `gpll4_early`, and `gpll6_early` represent primary alpha PLL outputs; paired postdiv clocks such as `gpll0`, `gpll2`, `gpll3`, `gpll4`, and `gpll6` expose divided outputs.
- `struct clk_fixed_factor` objects `gpll0_early_div` and `gpll6_early_div` create divide-by-two helper clocks. They are published through `gcc_msm8953_hws[]`, which is separate from the regmap-backed clock array.
- `gpll3_early` is the one PLL with explicit VCO metadata and runtime configuration. `gpll3_p_vco[]` constrains it to a 1-2 GHz range, and `gpll3_early_config` provides its alpha PLL programming values.
- As in other Qualcomm GCC drivers, mux selection is encoded with `struct parent_map` plus `struct clk_parent_data` arrays. These tables wire together XO, sleep clock, DSI byte/pixel PLLs, postdiv outputs, divide-by-two helpers, and multimedia parents.
- `struct clk_rcg2` objects define rate generators for APSS, BLSP, camera, CSI/CSIPHY, CPP, VFE, JPEG, display, SDCC, USB3, crypto, RBCPR, and general-purpose clocks. Their `struct freq_tbl` arrays capture allowed rates and parent/divider choices.
- `gcc_msm8953_clocks[]` is the central export table of regmap-backed clocks indexed by the dt-binding header `qcom,gcc-msm8953.h`. It includes both source clocks and branch clocks for consumers across the SoC.
- `struct gdsc` objects model power domains including `usb30_gdsc`, `venus_gdsc`, `venus_core0_gdsc`, `mdss_gdsc`, `jpeg_gdsc`, `vfe0_gdsc`, `vfe1_gdsc`, `oxili_gx_gdsc`, `oxili_cx_gdsc`, and `cpp_gdsc`. `cpp_gdsc` is notable for specifying two CX control/status registers through `cxcs`.
- `struct qcom_reset_map gcc_msm8953_resets[]` provides a compact reset-controller mapping for major blocks such as camera microcontroller, MSS, USB/QUSB PHY, MDSS, crypto, and SDCC.
- `struct qcom_cc_desc gcc_msm8953_desc` ties together regmap config, regmap-backed clocks, raw `clk_hw` exports, resets, and GDSCs for registration by the shared Qualcomm clock-controller helpers.

## Control flow
- Boot-time registration is performed by `core_initcall(gcc_msm8953_init)`, which registers the platform driver, and `module_exit(gcc_msm8953_exit)` removes it if the driver is unloaded.
- Device-tree matching is through `gcc_msm8953_match_table[]`, which contains only `qcom,gcc-msm8953`.
- The runtime probe path in `gcc_msm8953_probe()` is short:
  1. `qcom_cc_map(pdev, &gcc_msm8953_desc)` maps the GCC register block and returns a regmap.
  2. Errors from the map step are returned directly.
  3. `clk_alpha_pll_configure(&gpll3_early, regmap, &gpll3_early_config)` programs the only explicitly initialized PLL in this file.
  4. `qcom_cc_really_probe(&pdev->dev, &gcc_msm8953_desc, regmap)` registers clocks, helper `clk_hw`s, resets, and GDSCs.
- The rest of the file is static topology data. Fixed-factor helpers feed parent tables, parent tables feed RCGs, RCGs feed branch clocks, and the descriptor hands the assembled graph to the common probe helper.

## Dependencies
- Linux subsystem headers: `clk-provider.h`, `regmap.h`, `reset-controller.h`, `platform_device.h`, `module.h`, and `of.h`.
- Qualcomm local clock framework headers: `clk-alpha-pll.h`, `clk-branch.h`, `clk-rcg.h`, `common.h`, `gdsc.h`, and `reset.h`.
- Device-tree binding header `dt-bindings/clock/qcom,gcc-msm8953.h`, which provides the enum values used to index `gcc_msm8953_clocks[]`.
- Shared Qualcomm helper APIs used directly here: `qcom_cc_map`, `qcom_cc_really_probe`, and `clk_alpha_pll_configure`.

## Integration points
- Client drivers consume this controller through the GCC clock provider registered for `qcom,gcc-msm8953`. The clock ordering in `gcc_msm8953_clocks[]` must stay synchronized with the binding header because clients address clocks by ID rather than by local symbol.
- The separate `clk_hws` export path in `gcc_msm8953_desc` is an integration detail specific to this file. It exposes `gpll0_early_div` and `gpll6_early_div` for internal parent relationships that are useful beyond regmap-backed clock registration.
- Reset consumers integrate through the reset-controller mapping for major storage, display, and USB blocks.
- GDSC registration exposes power domains for USB3, camera/VFE, display, Venus, CPP, and split Oxili GPU domains. Multimedia and GPU drivers depend on these domains being registered alongside the associated clocks.
- Several parent tables reference external providers by firmware names such as `dsi0pll`, `dsi1pll`, `dsi0pllbyte`, `dsi1pllbyte`, `sleep`, and `xo`. Display and low-power integrations therefore depend on matching names from other clock providers or board descriptions.

## Risks
- The file mixes multiple export mechanisms: regmap-backed clocks in `gcc_msm8953_clocks[]` and raw helper clocks in `gcc_msm8953_hws[]`. A future maintainer could update one path without updating the other, breaking parent resolution in non-obvious ways.
- Only `gpll3_early` is explicitly configured in probe. If hardware assumptions about other PLLs change, the driver may still bind successfully but offer invalid rates or unstable derived clocks.
- This source is highly table-driven, so mistakes in parent-map selector values, frequency tables, or dt-binding indices will compile cleanly while causing wrong rates or wrong parents at runtime.
- The GDSC inventory includes both `oxili_gx_gdsc` and `oxili_cx_gdsc`, plus a `cpp_gdsc` with multi-register CX state. Those definitions imply more complex power-domain coordination than simple always-on gating; incorrect offsets or state handling could destabilize GPU or camera power management.
- Many subsystems share common PLL sources and divide-by-two helper outputs. A rate change propagated through `CLK_SET_RATE_PARENT` relationships, especially on display byte clocks or `gpll3`, can have wider impact than a local branch-clock change suggests.

## Test/build signals
- Build signal: the file should compile as part of the Qualcomm clock-controller drivers when alpha PLL support, local helper headers, and the MSM8953 dt-binding header are available.
- Probe signal: successful runtime bring-up requires both `qcom_cc_map()` and `qcom_cc_really_probe()` to succeed for a `qcom,gcc-msm8953` device node.
- PLL programming signal: `clk_alpha_pll_configure()` is the only explicit hardware programming step in probe, so early failures involving `gpll3_early` would likely block functional registration even if the static tables are correct.
- Integration test signal: the registered clocks and GDSCs heavily target BLSP serial blocks, camera, display, SDCC, USB3, Venus, crypto, and GPU domains, so those subsystems are the practical runtime validation surface for this driver.
