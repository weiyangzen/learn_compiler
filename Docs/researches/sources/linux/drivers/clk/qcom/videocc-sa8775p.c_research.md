# Research: sources/linux/drivers/clk/qcom/videocc-sa8775p.c

## Purpose
This driver implements the SA8775P/QCS8300 VIDEO_CC block. It exposes two PLLs, MVS0/MVS1 and companion C-domain clocks, sleep/XO sources, four GDSCs, resets, and probe-time special handling for the QCS8300 compatible.

## Important APIs/data structures
- `struct clk_alpha_pll video_pll0` and `video_pll1`: Lucid EVO PLLs configured with near-identical static alpha-pll settings.
- `struct clk_rcg2` roots for AHB, MVS0, MVS1, sleep, and XO clocks.
- `struct clk_regmap_div` read-only dividers for MVS0, MVS0C, MVS1, MVS1C, and SM observation.
- `struct clk_branch` gates for MVS0, MVS0C, MVS1, MVS1C, PLL lock monitor, and SM observation.
- `struct gdsc` instances for MVS0, MVS0C, MVS1, and MVS1C with parent-child relationships.
- `static const struct qcom_reset_map video_cc_sa8775p_resets[]`: interface and domain resets, including async reset bits for the C-domain clocks.
- Probe-time helper calls: `devm_pm_runtime_enable()`, `pm_runtime_resume_and_get()`, `qcom_cc_map()`, `clk_lucid_evo_pll_configure()`, `regmap_write()`, and `qcom_branch_set_clk_en()`.

## Control flow
- `video_cc_sa8775p_probe()` enables runtime PM and resumes the device before MMIO access.
- It maps registers with `qcom_cc_map()`, then configures both PLLs explicitly with `clk_lucid_evo_pll_configure()`.
- For the `qcom,qcs8300-videocc` compatible, probe writes `2` to `video_cc_mvs0c_div2_div_clk_src.reg` so MVS0 and MVS0C run at the same frequency.
- Probe then force-enables three clocks by writing through `qcom_branch_set_clk_en()` for AHB, sleep, and XO branches.
- Finally it calls `qcom_cc_really_probe()`, then drops the runtime PM reference.

## Dependencies
- Qualcomm PLL, branch, divider, GDSC, reset, and common CC helpers.
- Runtime PM.
- Device-tree IDs from `dt-bindings/clock/qcom,sa8775p-videocc.h`.

## Integration points
- Matches both `compatible = "qcom,qcs8300-videocc"` and `compatible = "qcom,sa8775p-videocc"`.
- Provides clocks, resets, and power domains to the SA8775P/QCS8300 video subsystem.
- Uses custom probe logic rather than driver-data metadata because the bring-up sequence includes runtime PM, explicit PLL programming, conditional divider programming, and force-enabling key branches.

## Risks
- The variant-specific divider write for QCS8300 is a hard-coded hardware workaround; if the compatible check or register offset changes, only that variant will regress.
- The file force-enables critical branches manually instead of via `driver_data.clk_cbcrs`, so later refactors must preserve that bespoke path.
- Power-domain parentage is explicit and important; breaking the MVS0/MVS1 to MVS0C/MVS1C relationships could disrupt power sequencing.

## Test/build signals
- Build signal is alignment with `qcom,sa8775p-videocc.h` and successful runtime-PM compilation.
- Runtime validation should cover both compatibles, especially the QCS8300 divider override and the force-enabled AHB/sleep/XO clocks.
- No explicit tests are embedded in the file.
