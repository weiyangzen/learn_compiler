# Research: sources/linux/drivers/clk/qcom/gpucc-sm8550.c

## Purpose
This file implements the SM8550 GPU clock controller. It models two Lucid OLE PLLs, FF/GMU/hub/XO roots, graphics-support branches, resets, and CX/GX GDSCs for a modern flagship GPU subsystem.

## Important APIs/data structures
- `gpu_cc_pll0` and `gpu_cc_pll1` are Lucid OLE PLLs configured during probe.
- `gpu_cc_ff_clk_src`, `gpu_cc_gmu_clk_src`, `gpu_cc_hub_clk_src`, and `gpu_cc_xo_clk_src` are the major RCG roots, with read-only dividers for demet and XO derivations.
- `gpu_cc_sm8550_clocks` exports AHB, CRC AHB, CX FF, CX GMU, CXO, frequency-measure, hub, memnoc, MND graphics, PLL, sleep, and XO-related clocks.
- `gpu_cc_sm8550_resets` covers ACD, CX, FAST_HUB, FF, GFX3D AON, GMU, GX, and XO resets.
- `gpu_cc_cx_gdsc` and `gpu_cc_gx_gdsc` both retain flip-flops; GX also uses `CLAMP_IO | POLL_CFG_GDSCR`.

## Control flow
After static declaration of the topology and descriptor, `gpu_cc_sm8550_probe()` maps the register block, configures both PLLs with `clk_lucid_ole_pll_configure()`, forces `GPU_CC_CXO_AON_CLK` and `GPU_CC_DEMET_CLK` on through `qcom_branch_set_clk_en()`, and then hands the descriptor to `qcom_cc_really_probe()` for registration.

## Dependencies
- Linux clock-provider, platform, module, and regmap APIs.
- Qualcomm Lucid OLE PLL support, branch and RCG helpers, regmap divider helpers, common CC framework, GDSC, and reset support.
- Device-tree bindings from `dt-bindings/clock/qcom,sm8550-gpucc.h`.

## Integration points
- Device tree must expose `qcom,sm8550-gpucc` and the required parent clocks.
- Consumers integrate with hub, GMU, memnoc, MND, and measurement-related clock IDs.
- Reset and power-domain consumers use the descriptor tables.
- The always-on CXO AON and demet branches reflect hardware policy encoded directly in probe.

## Risks
- Forced-on branches trade flexibility for presumed hardware safety and may conceal improper consumer usage.
- The driver exports many infrastructure clocks but not a direct GX graphics branch, so some graphics rate control likely lives through related roots or external consumers.
- No runtime PM sequencing is present, so probe assumes registers are accessible.
- The large reset surface and modern Lucid OLE programming make silent register-layout drift a risk on future silicon derivatives.

## Test/build signals
- Build signal: conventional GPL platform module relying on the newer Lucid OLE support path.
- Runtime signal: successful probe requires dual-PLL programming, the two forced-on branches, and descriptor registration.
- The presence of `gpu_cc_freq_measure_clk` is a hint that post-boot validation may include rate observation or debug tooling, not just enable/disable tests.
