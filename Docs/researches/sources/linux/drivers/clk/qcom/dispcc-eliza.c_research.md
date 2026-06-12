# Research: sources/linux/drivers/clk/qcom/dispcc-eliza.c

## Purpose
This file defines the display clock controller for the Qualcomm Eliza platform. It describes the full DISP_CC topology for display pipelines, including PLLs, parent maps, RCG sources, post-dividers, branch clocks, reset lines, and GDSCs, then hands that description to the shared QCOM clock-controller probe path.

## Important APIs/data structures
- Three PLL instances: `disp_cc_pll0`, `disp_cc_pll1`, and `disp_cc_pll2`, each with platform-specific `alpha_pll_config` and VCO tables.
- Parent-selection tables such as `disp_cc_parent_map_*` and `disp_cc_parent_data_*`, which encode how display sources can select XO, sleep clock, DSI PHY outputs, DP PHY clocks, HDMI PHY, and PLL outputs.
- Numerous `struct clk_rcg2` source generators for AHB, byte clocks, DP/HDMI/MDP/pixel/vsync/osc/sleep/XO sources.
- `struct clk_regmap_div` entries for byte, link, and HDMI pixel dividers.
- `struct clk_branch` entries for the consumer-visible leaf clocks.
- Two GDSCs, `mdss_gdsc` and `mdss_int2_gdsc`, and the reset table `disp_cc_eliza_resets`.
- `struct qcom_cc_driver_data` and `struct qcom_cc_desc` that package the entire controller for `qcom_cc_probe()`.

## Control flow
- Most of the file is declarative: static objects model the hardware tree in the order expected by the common clock framework and the DT binding indices.
- At probe time, `disp_cc_eliza_probe()` simply calls `qcom_cc_probe()` with `disp_cc_eliza_desc`.
- The shared probe path in `common.c` then maps registers, configures the three PLLs, force-enables critical branch CBCRs, runs `clk_eliza_regs_configure()`, registers resets and GDSCs, registers all regmap-backed clocks, and publishes the OF provider.
- The only Eliza-specific imperative hook is `clk_eliza_regs_configure()`, which sets `BIT(4)` in `DISP_CC_MISC_CMD` to enable clock gating for MDP clocks.
- Runtime clock control after probe is delegated to the generic clock ops attached to each PLL, RCG, divider, and branch instance.

## Dependencies
- QCOM local clock building blocks: alpha PLL, branch, PLL helpers, RCG, regmap divider, regmap mux, GDSC, reset, and the shared `common.h` probe stack.
- DT binding IDs from `dt-bindings/clock/qcom,eliza-dispcc.h`.
- RPM-aware shared probe behavior via `.use_rpm = true` in the controller descriptor.

## Integration points
- The parent-data arrays connect this controller to external clock inputs from BI TCXO, sleep clock, DSI PHY PLL outputs, DP PHY PLL outputs, and HDMI PHY PLL.
- `disp_cc_eliza_desc` exports the clock tree, reset map, and power domains to the generic QCOM CC framework.
- Critical CBCR offsets keep sleep, XO, and RSCC support clocks alive early in boot.
- OF integration is through compatible `qcom,eliza-dispcc` and the clock indices defined by the paired DT binding header.

## Risks
- The file is almost entirely static topology data, so index/order mistakes between DT bindings, clock arrays, and reset/GDSC arrays are the primary maintenance hazard.
- Parent maps encode sparse hardware selector values; changing parent order without keeping the map aligned would silently misroute clocks.
- The custom MDP clock-gating register write is platform-specific and easy to miss if the controller is refactored or split.
- `.use_rpm = true` means successful bring-up depends on runtime PM and any RPM-managed dependencies being available during probe.

## Test/build signals
- Build-time signal: this is a `module_platform_driver` for compatible `qcom,eliza-dispcc`, and it only builds if the QCOM clock helper types and Eliza DT bindings are present.
- Runtime signal: probe success depends on `qcom_cc_probe()` completing PLL configuration, GDSC/reset registration, and OF clock-provider installation.
- No dedicated tests are present; validation is typically DT probe success plus functional display clock, reset, and power-domain behavior on Eliza hardware.
