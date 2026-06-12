# Research: sources/linux/drivers/clk/qcom/gpucc-sm6115.c

## Purpose
This driver registers the SM6115 GPU clock controller, centered on two configurable PLLs, GMU and GX graphics roots, a modest branch set, one reset, and CX/GX GDSCs for a midrange GPU block.

## Important APIs/data structures
- `gpu_cc_pll0` and `gpu_cc_pll1` are default alpha PLLs, with PLL0 marked `SUPPORTS_DYNAMIC_UPDATE`.
- `gpu_cc_gmu_clk_src` and `gpu_cc_gx_gfx3d_clk_src` are the main RCG roots; the graphics path also exports aux outputs as separate clocks.
- `gpu_gx_gdsc` includes `SW_RESET | VOTABLE | CLAMP_IO` and references `GPU_GX_BCR`, while `gpu_cx_gdsc` is a simpler votable domain.
- `gpu_cc_sm6115_clocks`, `gpu_cc_sm6115_resets`, `gpu_cc_sm6115_gdscs`, and `gpu_cc_sm6115_desc` define exported resources.
- Probe uses `qcom_branch_set_wakeup()`, `qcom_branch_set_sleep()`, `qcom_branch_set_force_mem_core()`, and `qcom_branch_set_force_periph_on()`.

## Control flow
The file statically declares PLLs, roots, branches, resets, GDSCs, and the descriptor. `gpu_cc_sm6115_probe()` maps the register block, programs both PLLs with `clk_alpha_pll_configure()`, applies recommended wake/sleep settings to `gpu_cc_cx_gmu_clk`, then forces memory-core and peripheral-on behavior for `gpu_cc_gx_gfx3d_clk`. After those hardware-specific adjustments it calls `qcom_cc_really_probe()`.

## Dependencies
- Linux clock-provider, platform, and regmap support.
- Qualcomm alpha PLL, branch, RCG, divider, mux, PHY mux, GDSC, reset, and common CC helpers.
- Device-tree bindings from `dt-bindings/clock/qcom,sm6115-gpucc.h`.

## Integration points
- Device tree must provide `qcom,sm6115-gpucc` plus GCC GPU GPLL parent sources.
- Consumers can bind to both full PLL outputs and aux outputs, not just leaf graphics and GMU branches.
- Power-domain consumers integrate with CX/GX GDSCs, and reset consumers get the single GX reset.
- Hardware stability policy for GMU and GX graphics is encoded through the branch helper calls in probe.

## Risks
- The probe-time force-memory-core and force-peripheral-on settings bypass ordinary consumer-driven enable semantics and can mask deeper sequencing problems.
- Only one reset is modeled locally, which may be sufficient for this block but limits reset-debug surface.
- Dynamic-update support on PLL0 implies rate changes may occur at runtime; that raises the bar for safe parent/consumer integration.
- The file mixes ordinary branches with exported aux PLL outputs, increasing the number of externally visible rate sources to validate.

## Test/build signals
- Build signal: standard platform module with GPL licensing and broad Qualcomm clock helper dependencies.
- Runtime signal: successful bring-up requires both PLLs to program, GMU wake/sleep values to be set, and GX graphics force bits to be applied before registration.
- The explicit use of branch helper APIs instead of raw `regmap_update_bits()` makes this driver a clearer reference for newer helper-based GPUCC tuning.
