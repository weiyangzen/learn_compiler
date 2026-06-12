# Research: sources/linux/drivers/clk/qcom/gpucc-sm8650.c

## Purpose
Implements the SM8650 GPU clock controller. The file defines two GPU PLLs, multiple root clock generators and branch clocks, reset lines, and two GPU power domains, then registers them as a Qualcomm clock-controller block for the SM8650 GPU subsystem.

## Important APIs/data structures
- `struct clk_alpha_pll gpu_cc_pll0` and `gpu_cc_pll1` with `clk_lucid_ole_pll_configure()` program the two Lucid OLE PLLs from fixed `alpha_pll_config` tables.
- `struct clk_rcg2` instances such as `gpu_cc_ff_clk_src`, `gpu_cc_gmu_clk_src`, and `gpu_cc_hub_clk_src` define selectable sources and frequency tables.
- `struct clk_branch` instances expose consumer-visible gates such as `gpu_cc_cx_gmu_clk`, `gpu_cc_gx_gfx3d_clk`, and `gpu_cc_memnoc_gfx_clk`.
- `struct gdsc gpu_cx_gdsc` and `gpu_gx_gdsc` model the CX and GX GPU power domains, including GX reset coordination and clamp handling.
- `struct qcom_reset_map gpu_cc_sm8650_resets[]` maps block reset IDs to register offsets.
- `struct qcom_cc_desc gpu_cc_sm8650_desc` is the integration descriptor passed into the common Qualcomm clock-controller helpers.

## Control flow
Static initialization builds parent maps, frequency tables, dividers, branch clocks, GDSCs, reset maps, and the master clock array. `gpu_cc_sm8650_probe()` maps the controller registers with `qcom_cc_map()`, programs both PLLs, and hands the fully described controller to `qcom_cc_really_probe()`. The platform driver binds only to `"qcom,sm8650-gpucc"`.

## Dependencies
- Linux common clock framework primitives from the Qualcomm clock stack: alpha PLL, RCG, divider, mux, branch, reset, and GDSC helpers.
- Device-tree bindings from `qcom,sm8650-gpucc.h` for exported clock/reset IDs.
- A memory-mapped register block accessible through `regmap`.

## Integration points
- Exposes all exported GPU clocks through the `gpu_cc_sm8650_clocks[]` table, including GMU, hub, graphics, XO, and measurement paths.
- Exposes resets for XO, GX, CX, GFX3D AON, ACD, fast hub, FF, GMU, and GX ACD iroot logic.
- Exposes GPU CX and GX power domains through the GDSC tables.
- Relies on parent clocks from DT indexes for TCXO and GPLL0 outputs.

## Risks
- The file is highly table-driven; a wrong register offset, frequency table entry, or parent selector silently misprograms hardware.
- `gpu_gx_gdsc` couples reset sequencing with power-domain enable, so mismatched reset IDs would break GX bring-up.
- No runtime PM wrapper exists here; the probe assumes the register block is directly accessible when mapped.

## Test/build signals
- Build signals are the module registration path, the OF match table, and successful compilation against Qualcomm clock framework headers and SM8650 DT bindings.
- Probe success depends on `qcom_cc_map()`, both PLL configuration calls, and `qcom_cc_really_probe()` succeeding.
- There are no inline tests; practical validation is successful driver probe plus correct GPU clock/reset/power-domain visibility to consumers.
