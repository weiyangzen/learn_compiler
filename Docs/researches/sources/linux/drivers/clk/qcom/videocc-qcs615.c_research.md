# Research: sources/linux/drivers/clk/qcom/videocc-qcs615.c

## Purpose
This file implements the QCS615 VIDEO_CC block, exporting one PLL, sleep and Venus clock roots, video codec and Venus branch clocks, resets, and two GDSCs for the VCODEC0 and Venus domains.

## Important APIs/data structures
- `struct clk_alpha_pll video_pll0`: default alpha PLL configured through an embedded `alpha_pll_config`.
- `struct clk_rcg2 video_cc_sleep_clk_src` and `video_cc_venus_clk_src`: root generators for the sleep and performance domains.
- `struct clk_branch` gates for sleep, VCODEC0 AXI/core, Venus AHB, Venus control AXI, and Venus control core clocks.
- `struct gdsc vcodec0_gdsc` and `venus_gdsc`: power domains with explicit wait values and polling flags.
- `static const struct qcom_reset_map video_cc_qcs615_resets[]`: three reset lines for interface, VCODEC0, and Venus.
- `static struct clk_alpha_pll *video_cc_qcs615_plls[]` and `video_cc_qcs615_critical_cbcrs[]`: metadata consumed through `qcom_cc_driver_data`.
- `static const struct qcom_cc_desc video_cc_qcs615_desc`: top-level descriptor.

## Control flow
- The driver statically declares the PLL, RCGs, branches, resets, GDSCs, and driver-data metadata.
- Probe is a thin `qcom_cc_probe()` call.
- The shared Qualcomm CC layer is expected to configure the PLL via `driver_data.alpha_plls`, force `VIDEO_CC_XO_CLK` on via `driver_data.clk_cbcrs`, and register clocks, resets, and GDSCs.

## Dependencies
- Qualcomm PLL, branch, RCG, GDSC, reset, and common CC infrastructure.
- Device-tree IDs from `dt-bindings/clock/qcom,qcs615-videocc.h`.
- Platform-device and regmap support.

## Integration points
- Matches `compatible = "qcom,qcs615-videocc"`.
- Supplies clocks, resets, and power domains for the QCS615 video subsystem.
- Depends on common CC driver-data handling rather than a custom probe function for PLL configuration.

## Risks
- The file mixes declarative topology with critical-clock driver-data metadata; regressions in shared CC handling would break this provider even though local probe is trivial.
- Venus and VCODEC0 core clocks both depend on the same Venus source RCG, so bad rate programming propagates across multiple consumers.
- Reset-map/index mismatches with the binding header remain the dominant maintenance risk.

## Test/build signals
- Build signal is consistency with `qcom,qcs615-videocc.h` and shared Qualcomm CC driver-data support.
- Runtime validation should confirm the PLL is configured, `VIDEO_CC_XO_CLK` stays enabled, and both GDSCs appear and operate correctly.
- No local tests are included.
