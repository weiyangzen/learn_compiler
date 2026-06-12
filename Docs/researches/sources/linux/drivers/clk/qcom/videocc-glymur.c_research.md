# Research: sources/linux/drivers/clk/qcom/videocc-glymur.c

## Purpose
This driver implements the Glymur VIDEO_CC block. It defines one PLL, multiple MVS clock domains, freerun and shift clocks, three GDSCs, reset lines, and a small amount of SoC-specific register programming delegated through Qualcomm CC driver data.

## Important APIs/data structures
- `struct clk_alpha_pll video_cc_pll0`: Taycan EKO T PLL configured for a 720 MHz base setup.
- `struct clk_rcg2` roots for AHB, MVS0, sleep, and XO sources.
- `struct clk_regmap_div` dividers for MVS0, MVS0C, and MVS1 derived paths.
- `struct clk_branch` gates for MVS0, MVS0C, MVS1, their freerun/shift clocks, and supporting infrastructure.
- `struct gdsc` instances for `video_cc_mvs0c_gdsc`, `video_cc_mvs0_gdsc`, and `video_cc_mvs1_gdsc`.
- `static const struct qcom_reset_map video_cc_glymur_resets[]`: reset and async-reset entries for interface and freerun paths.
- `static const u32 video_cc_glymur_critical_cbcrs[]`: AHB, sleep, and XO clocks that the common layer should keep enabled.
- `clk_glymur_regs_configure()`: custom hook that sets `BIT(0)` in register `0x9f24`.
- `static const struct qcom_cc_driver_data video_cc_glymur_driver_data`: provides PLLs, critical CBCRs, and register-configuration callback.

## Control flow
- The file statically defines the entire video clock tree and power-domain topology.
- Probe is simple: `video_cc_glymur_probe()` forwards to `qcom_cc_probe()`.
- The heavy lifting happens through `video_cc_glymur_desc` and `video_cc_glymur_driver_data`, which tell the shared Qualcomm CC layer to configure the PLL, force critical clocks on, run `clk_glymur_regs_configure()`, and register the GDSCs and resets.
- `use_rpm = true` in the descriptor indicates the common probe path should integrate RPM-aware handling for this provider.

## Dependencies
- Qualcomm PLL, branch, RCG, divider, GDSC, reset, and common CC support.
- Device-tree bindings from `dt-bindings/clock/qcom,glymur-videocc.h`.
- Platform-device and regmap infrastructure.

## Integration points
- Matches `compatible = "qcom,glymur-videocc"`.
- Supplies clocks, resets, and power domains for the video hardware pipeline.
- Depends on the common CC core honoring `driver_data.alpha_plls`, `driver_data.clk_cbcrs`, and `driver_data.clk_regs_configure`.

## Risks
- Hardware bring-up depends on the opaque register tweak in `clk_glymur_regs_configure()`; if that side effect is dropped or moved, reset/clock synchronization may regress.
- The single PLL fans out into several high-rate video domains, so a bad PLL configuration affects the whole block.
- The file uses raw CBCR offsets and reset offsets extensively; binding drift or register-layout updates are high-risk maintenance points.

## Test/build signals
- Build signal is consistency with `qcom,glymur-videocc.h` and successful compilation of the driver-data hooks.
- Runtime validation should confirm PLL setup, registration of clocks/resets/GDSCs, and always-on AHB/sleep/XO behavior.
- There are no explicit tests in the file.
