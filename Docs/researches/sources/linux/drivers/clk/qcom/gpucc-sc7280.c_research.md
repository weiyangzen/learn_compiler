# Research: sources/linux/drivers/clk/qcom/gpucc-sc7280.c

## Purpose
This driver implements the SC7280 GPU clock controller. It adds dual local PLLs, hub clocking, MND graphics branches, SMMU vote support, and CX/GX GDSCs on top of the smaller SC7180-style GPUCC structure.

## Important APIs/data structures
- `gpu_cc_pll0` and `gpu_cc_pll1` are Lucid PLLs, but only PLL1 receives explicit configuration in probe.
- `gpu_cc_gmu_clk_src`, `gpu_cc_hub_clk_src`, and related divider clocks drive GMU and hub logic; `gpu_cc_mnd1x_0_gfx3d_clk` and `gpu_cc_mnd1x_1_gfx3d_clk` expose auxiliary graphics branches.
- `gpu_cc_sc7280_clocks` is the main exported clock table.
- `gpu_cc_sc7280_desc` reuses `gpu_cc_sc7180_gdscs`, showing the power-domain model is shared with SC7180-style CX/GX GDSCs.
- Probe uses both `qcom_branch_set_clk_en()` and direct `regmap_update_bits()` to keep key clocks active.

## Control flow
After static declaration of PLLs, RCGs, branch clocks, GDSCs, and the descriptor, `gpu_cc_sc7280_probe()` maps the block, configures `gpu_cc_pll1` with `clk_lucid_pll_configure()`, then forces `GPU_CC_CB_CLK` and `GPUCC_CX_GMU_CLK` on using `qcom_branch_set_clk_en()`. It also sets bit 13 on the CX GMU clock register, likely to force peripheral logic or a related hardware workaround. The final registration step is `qcom_cc_really_probe()`.

## Dependencies
- Linux clock framework and regmap.
- Qualcomm clock helpers for Lucid PLLs, RCGs, dividers, branches, GDSCs, and the common CC layer.
- Reset support headers are included, though this file’s descriptor does not expose a reset map.
- Device-tree bindings from `dt-bindings/clock/qcom,gpucc-sc7280.h`.

## Integration points
- Device tree must bind `qcom,sc7280-gpucc` and provide `bi_tcxo`, `gcc_gpu_gpll0_clk_src`, and `gcc_gpu_gpll0_div_clk_src`.
- Consumers use the exported hub, GMU, sleep, MND, and PLL clock IDs.
- The reuse of SC7180 GDSC objects ties SC7280 power-domain semantics to the older two-domain layout.
- Always-on CB and CX GMU branches are part of hardware integration, not optional policy.

## Risks
- `gpu_cc_pll0` is declared and exported but not explicitly configured in local probe, so its correctness depends on hardware defaults or framework behavior.
- The descriptor exposes no reset table despite including `reset.h`; reset sequencing may be missing or intentionally external.
- The direct bit-13 write to the CX GMU register is unexplained locally and could be fragile across revisions.
- Shared GDSC objects reduce duplication but can hide SoC-specific domain differences.

## Test/build signals
- Build signal: standard module with GPL v2 licensing.
- Runtime signal: correct bring-up depends on PLL1 programming and the two forced-on branches before `qcom_cc_really_probe()`.
- The use of MND graphics branches and hub clocks suggests this SoC has a more distributed GPU clock tree than SC7180 and should be tested accordingly.
