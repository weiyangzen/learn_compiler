# Research: sources/linux/drivers/clk/qcom/videocc-sc7180.c

## Purpose
This file implements the SC7180 VIDEO_CC block. It exposes a Fabia PLL, a shared Venus root clock, VCODEC0 and Venus branch clocks, and two GDSCs for the Venus and VCODEC0 domains.

## Important APIs/data structures
- `struct clk_alpha_pll video_pll0`: Fabia PLL using a local `pll_vco` table.
- `struct clk_rcg2 video_cc_venus_clk_src`: main shared root for the video performance clocks.
- `struct clk_branch` gates for VCODEC0 AXI/core and Venus AHB/control AXI/control core clocks.
- `struct gdsc venus_gdsc` and `vcodec0_gdsc`: power domains, with `vcodec0_gdsc` marked `HW_CTRL_TRIGGER`.
- `static const struct qcom_cc_desc video_cc_sc7180_desc`: descriptor consumed after probe-time PLL programming.

## Control flow
- `video_cc_sc7180_probe()` maps the register block with `qcom_cc_map()`.
- It initializes a local `alpha_pll_config`, fills in `l`, `alpha`, and user control fields, then calls `clk_fabia_pll_configure(&video_pll0, regmap, &video_pll0_config)`.
- Probe force-enables the `VIDEO_CC_XO_CLK` branch by setting `BIT(0)` at register `0x984`.
- It then finalizes registration with `qcom_cc_really_probe()`.
- Driver registration uses `module_platform_driver()`.

## Dependencies
- Qualcomm PLL, branch, RCG, GDSC, and common CC support.
- Device-tree bindings from `dt-bindings/clock/qcom,videocc-sc7180.h`.
- Platform-device and regmap support.

## Integration points
- Matches `compatible = "qcom,sc7180-videocc"`.
- Supplies clocks and power domains for the SC7180 video subsystem.
- Uses explicit probe-time PLL programming and manual always-on clock enable instead of delegating those steps through driver data.

## Risks
- The PLL configuration is assembled in probe rather than stored as a static object, so future changes must preserve all four initialized fields to avoid incomplete programming.
- The manual `regmap_update_bits()` to keep `VIDEO_CC_XO_CLK` enabled is a hardware requirement hidden as a raw register write.
- No reset lines are exported here, so downstream reset expectations must be handled elsewhere.

## Test/build signals
- Build signal is successful compilation against `qcom,videocc-sc7180.h`.
- Runtime validation should confirm PLL lock, visibility of the registered clocks, and availability of both GDSCs.
- There are no explicit tests in the file.
