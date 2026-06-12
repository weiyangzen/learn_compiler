# Research: sources/linux/drivers/clk/qcom/videocc-milos.c

## Purpose
This driver implements the Milos VIDEO_CC block. It provides one PLL, MVS0 and MVS0C domains, shift clocks, resets, two GDSCs, and a set of critical clocks that should remain enabled.

## Important APIs/data structures
- `struct clk_alpha_pll video_cc_pll0`: Lucid OLE PLL configured around a 604.8 MHz setup.
- `struct clk_rcg2` roots for AHB, MVS0, sleep, and XO sources.
- `struct clk_regmap_div` dividers for MVS0 and MVS0C derived paths.
- `struct clk_branch` gates for MVS0, MVS0C, and their shift clocks.
- `struct gdsc video_cc_mvs0c_gdsc` and `video_cc_mvs0_gdsc`: nested power domains, with MVS0 depending on MVS0C.
- `static const struct qcom_reset_map video_cc_milos_resets[]`: interface and domain resets plus an async reset on `VIDEO_CC_MVS0C_CLK`.
- `static const u32 video_cc_milos_critical_cbcrs[]`: AHB, sleep, and XO CBCRs that the common layer keeps enabled.
- `static const struct qcom_cc_driver_data video_cc_milos_driver_data`: supplies PLL and critical-clock metadata to the common probe logic.

## Control flow
- Static declarations define the full clock and GDSC topology.
- The descriptor sets `use_rpm = true`, so the common Qualcomm CC path handles RPM-aware setup.
- `video_cc_milos_probe()` directly calls `qcom_cc_probe()`.
- Shared probe code is expected to configure the PLL, force the critical clocks on, and register clocks, resets, and GDSCs.

## Dependencies
- Qualcomm PLL, branch, RCG, divider, GDSC, reset, and common CC helpers.
- Device-tree binding IDs from `dt-bindings/clock/qcom,milos-videocc.h`.
- Platform-device and regmap support.

## Integration points
- Matches `compatible = "qcom,milos-videocc"`.
- Exposes the video clocks, resets, and power domains to Milos video consumers.
- Relies on the common CC core to interpret `driver_data.alpha_plls` and `driver_data.clk_cbcrs`.

## Risks
- The file uses `clk_alpha_pll_lucid_evo_ops` with a `CLK_ALPHA_PLL_TYPE_LUCID_OLE` register layout, which is intentional here but easy to misread during maintenance.
- Critical clock offsets are raw register numbers; if the register layout changes, the provider may silently stop keeping essential clocks on.
- The nested GDSC dependency means MVS0 power control correctness depends on MVS0C registration and parent linkage remaining intact.

## Test/build signals
- Build signal is alignment with `qcom,milos-videocc.h` and successful compilation of the common driver-data path.
- Runtime validation is successful PLL setup, GDSC registration, and availability of MVS0/MVS0C clocks to consumers.
- There are no explicit tests in the file.
