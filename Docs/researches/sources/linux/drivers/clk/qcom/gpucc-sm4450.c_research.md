# Research: sources/linux/drivers/clk/qcom/gpucc-sm4450.c

## Purpose
This driver implements a large SM4450 GPU clock controller with two Lucid Evo PLLs, multiple root generators for FF, GMU, GX graphics, hub, and XO paths, several divider-only feeds, broad branch coverage, resets, and CX/GX GDSCs.

## Important APIs/data structures
- `gpu_cc_pll0` and `gpu_cc_pll1` are local Lucid Evo PLLs; the file uses both main/even/odd parent possibilities in its root clock maps.
- `gpu_cc_ff_clk_src`, `gpu_cc_gmu_clk_src`, `gpu_cc_gx_gfx3d_clk_src`, `gpu_cc_hub_clk_src`, and `gpu_cc_xo_clk_src` are the major `struct clk_rcg2` roots.
- Read-only `clk_regmap_div` objects such as `gpu_cc_demet_div_clk_src`, `gpu_cc_hub_ahb_div_clk_src`, `gpu_cc_hub_cx_int_div_clk_src`, and `gpu_cc_xo_div_clk_src` derive fixed sub-rates from roots.
- `gpu_cc_sm4450_clocks`, `gpu_cc_sm4450_resets`, `gpu_cc_sm4450_gdscs`, and `gpu_cc_sm4450_desc` expose a broad GPUCC resource surface.
- Probe explicitly keeps `GPU_CC_CB_CLK`, `GPU_CC_CXO_AON_CLK`, and `GPU_CC_DEMET_CLK` enabled.

## Control flow
The file statically declares parent maps, frequency tables, dividers, branches, resets, GDSCs, and the descriptor. `gpu_cc_sm4450_probe()` maps the register block with `qcom_cc_map()`, configures both PLLs with `clk_lucid_evo_pll_configure()`, then forces three key branches on with `qcom_branch_set_clk_en()`. After that it calls `qcom_cc_really_probe()` to register the clocks, resets, and GDSCs with the framework.

## Dependencies
- Linux clock-provider, module, platform, and regmap APIs.
- Qualcomm Lucid Evo PLL support, branch and RCG helpers, regmap divider helpers, common CC support, GDSC, and reset support.
- Device-tree bindings from `dt-bindings/clock/qcom,sm4450-gpucc.h`.

## Integration points
- Device tree must provide `qcom,sm4450-gpucc` and parent clocks indexed by the DT enums.
- Consumers integrate with a broad exported clock set, including demet, FF, GMU, hub, memnoc, graphics, and XO clocks.
- Reset consumers receive many BCR entries, and power management integrates through CX/GX GDSCs.
- The always-on branches are explicit hardware integration policy encoded in probe.

## Risks
- This is a large hand-authored topology; errors in parent-map ordering or repeated PLL parent references would be difficult to spot.
- Several roots reuse the same frequency table or parent sets, so silent coupling between GMU and FF/hub policies is possible.
- Always-on branch decisions are hard-coded and may trade power for stability.
- The lack of runtime PM handling means probe assumes register access is always available once the platform device exists.

## Test/build signals
- Build signal: large module with many Qualcomm clock helper dependencies and GPL licensing.
- Runtime signal: successful bring-up depends on both PLLs configuring and the three forced-on branches being enabled before registration.
- The breadth of the exported clock table suggests validation should cover hub and demet behavior in addition to core graphics clocks.
