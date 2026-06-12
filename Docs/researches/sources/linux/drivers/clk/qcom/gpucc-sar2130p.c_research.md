# Research: sources/linux/drivers/clk/qcom/gpucc-sar2130p.c

## Purpose
This file implements the SAR2130P GPU clock controller. It provides two Lucid OLE PLLs, branch and root clocks for FF, GMU, hub, and interconnect paths, a small reset map, and CX/GX GDSCs for the GPU power domains.

## Important APIs/data structures
- `gpu_cc_pll0` and `gpu_cc_pll1` are the local Lucid OLE PLLs, each with explicit static rate configuration.
- `gpu_cc_sar2130p_clocks` exports the controller’s clock endpoints, including hub, GMU, sleep, and SMMU vote clocks.
- `gpu_cc_sar2130p_resets` only lists ACD, GX ACD iroot, and GX resets, so the reset surface is intentionally smaller than some newer GPUCC blocks.
- `gpu_cc_sar2130p_gdscs` exports separate CX and GX domains.
- `gpu_cc_sar2130p_desc` is consumed by the common Qualcomm CC registration path after local PLL programming.

## Control flow
Static declarations define the topology. In `gpu_cc_sar2130p_probe()`, the driver maps the controller with `qcom_cc_map()`, programs both PLLs using `clk_lucid_ole_pll_configure()`, and explicitly forces `GPU_CC_DEMET_CLK` on through `qcom_branch_set_clk_en()`. Only after this local hardware preparation does it call `qcom_cc_really_probe()` to register all clocks, resets, and GDSCs. Matching is straightforward through `qcom,sar2130p-gpucc`.

## Dependencies
- Linux clock framework and regmap support.
- Qualcomm alpha PLL, branch, RCG, and common CC helpers.
- GDSC and reset support.
- Device-tree clock and reset bindings from `qcom,sar2130p-gpucc.h`.

## Integration points
- Consumers bind to the SAR2130P clock and reset IDs defined in the device-tree binding headers.
- The always-enabled demet branch is a local integration point with hardware stability requirements.
- The CX and GX GDSCs integrate with power-domain consumers and GPU sequencing.
- PLL configuration is fully local here rather than descriptor-driven, so the driver itself owns early hardware initialization.

## Risks
- The file uses raw register offsets indirectly through the branch object and explicitly keeps `GPU_CC_DEMET_CLK` always enabled; incorrect assumptions there could waste power or hide sequencing bugs.
- The narrow reset map may be incomplete for future hardware revisions if additional BCRs become relevant.
- There is no runtime PM handling, so probe assumes the block is accessible when mapped.
- PLL parameters are hard-coded and would need manual maintenance for future silicon variants.

## Test/build signals
- Build signal: platform driver metadata is standard and uses GPL licensing.
- Runtime signal: successful bring-up requires both Lucid OLE PLLs to configure cleanly before `qcom_cc_really_probe()`.
- The explicit always-on demet branch is a clear hardware bring-up hint and should be preserved in validation on real devices.
