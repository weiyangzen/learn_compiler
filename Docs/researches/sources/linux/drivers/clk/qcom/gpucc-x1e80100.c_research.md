# Research: sources/linux/drivers/clk/qcom/gpucc-x1e80100.c

## Purpose
Implements the GPU clock controller for the X1E80100 platform. It combines two different PLL types, multiple source generators and gates, reset controls, and CX/GX power domains for the GPU block.

## Important APIs/data structures
- `gpu_cc_pll0` is a Zonda OLE alpha PLL configured by `clk_zonda_pll_configure()`.
- `gpu_cc_pll1` is a Lucid OLE alpha PLL configured by `clk_lucid_evo_pll_configure()`.
- `gpu_cc_xo_clk_src`, `gpu_cc_demet_div_clk_src`, and `gpu_cc_xo_div_clk_src` add XO-derived support paths beyond the standard GMU/FF/hub sources.
- `gpu_cc_x1e80100_clocks[]` exports branch clocks including `GPU_CC_MND1X_{0,1}_GFX3D_CLK`, which are specific to this controller.
- `gpu_cx_gdsc` and `gpu_gx_gdsc` define the two GPU power domains, with GX using `gdsc_gx_do_nothing_enable`.
- `gpu_cc_x1e80100_desc` is the descriptor passed to `qcom_cc_really_probe()`.

## Control flow
Most logic is static table construction. `gpu_cc_x1e80100_probe()` maps registers with `qcom_cc_map()`, programs PLL0 and PLL1 with their type-specific helpers, force-enables the CB clock through `qcom_branch_set_clk_en(regmap, 0x93a4)`, then registers the whole controller with `qcom_cc_really_probe()`.

## Dependencies
- Qualcomm clock framework support for Zonda and Lucid PLL families, RCGs, dividers, branches, resets, and GDSCs.
- X1E80100 GPUCC and reset DT binding IDs.
- The common Qualcomm clock-controller mapping/probe helpers from `common.h`.

## Integration points
- Publishes GPU clocks, resets, and GDSCs to downstream GPU/GMU consumers.
- Consumes TCXO and GPLL0-derived parents through DT indexes.
- Integrates always-on behavior for the CB clock by directly setting a branch enable bit before final registration.

## Risks
- This file mixes manual register pokes with framework registration, so future changes must keep the direct `qcom_branch_set_clk_en()` write aligned with the descriptor tables.
- Having two PLL implementations in one file increases the chance of mismatched helper selection or config-table reuse mistakes.
- Power-domain and reset definitions are tightly coupled to the GX/CX block layout; offset drift would be hard to diagnose from the static tables alone.

## Test/build signals
- Build requires both Zonda and Lucid PLL support to be present in the Qualcomm clock code.
- Runtime validation centers on successful register mapping, both PLL programming calls, successful common probe, and persistent enablement of the CB branch.
- There are no self-tests; bring-up evidence would be successful GPU consumer clock requests and stable GPU domain transitions.
