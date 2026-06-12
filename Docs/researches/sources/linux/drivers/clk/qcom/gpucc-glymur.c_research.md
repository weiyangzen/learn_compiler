# Research: sources/linux/drivers/clk/qcom/gpucc-glymur.c

## Purpose
This driver describes and registers the GPU clock controller for the Qualcomm Glymur platform. It defines one GPU PLL, several root clock generators and branch clocks, one CX GDSC power domain, reset mappings, and the regmap/driver metadata needed by the shared Qualcomm clock-controller framework.

## Important APIs/data structures
- PLL definition:
  `gpu_cc_pll0_config`, `gpu_cc_pll0`, and `gpu_cc_pll0_out_even` program a Taycan EKO T alpha PLL with an 1150 MHz base configuration and exported even post-divider output.
- Parent topology:
  `gpu_cc_parent_map_*` and `gpu_cc_parent_data_*` describe selectable sources from `bi_tcxo`, GPLL0 outputs, and local PLL outputs.
- RCGs and frequency tables:
  `gpu_cc_ff_clk_src`, `gpu_cc_gmu_clk_src`, and `gpu_cc_hub_clk_src` map named GPU clock sources to discrete frequencies.
- Branch clocks:
  examples include `gpu_cc_ahb_clk`, `gpu_cc_cx_ff_clk`, `gpu_cc_cx_gmu_clk`, `gpu_cc_gx_gmu_clk`, `gpu_cc_hub_aon_clk`, and vote-style interconnect clocks.
- Power domain:
  `gpu_cc_cx_gdsc` uses `POLL_CFG_GDSCR | RETAIN_FF_ENABLE` with custom wait timings and a hardware-status register.
- Registration metadata:
  `gpu_cc_glymur_clocks[]`, `gpu_cc_glymur_gdscs[]`, `gpu_cc_glymur_resets[]`, `gpu_cc_glymur_driver_data`, and `gpu_cc_glymur_desc`.

## Control flow
Most of the file is declarative: it builds the static clock/power/reset graph consumed by the common Qualcomm clock code. At probe time, `gpu_cc_glymur_probe()` calls `qcom_cc_probe(pdev, &gpu_cc_glymur_desc)`.

`qcom_cc_probe()` receives the regmap configuration, clock table, reset table, GDSC table, and driver data. From this file's side, that means the framework can register:
- the PLL and its post-divider,
- the RCGs and downstream branch clocks,
- the CX GDSC power domain through the generic GDSC layer,
- the reset-controller mappings,
- and the set of critical CBCRs that should remain enabled.

The file therefore encodes a clock tree where hub/AHB/CX/GX clocks fan out from shared source clocks, with rate propagation enabled on many paths through `CLK_SET_RATE_PARENT`.

## Dependencies
- Common Qualcomm clock framework headers: `common.h`, `clk-alpha-pll.h`, `clk-branch.h`, `clk-rcg.h`, `clk-regmap*.h`, `reset.h`.
- GDSC support through `gdsc.h`.
- Device-tree clock IDs from `dt-bindings/clock/qcom,glymur-gpucc.h`.
- Linux platform driver, regmap, and common clock framework infrastructure.

## Integration points
- Device tree compatible string: `"qcom,glymur-gpucc"`.
- Exposes clock IDs, resets, and one GDSC to GPU and interconnect consumers.
- Uses `use_rpm = true`, signaling dependence on RPM-backed shared clock-controller behavior in the common framework.
- Critical CBCRs (`GPU_CC_CB_CLK`, `GPU_CC_CXO_AON_CLK`, `GPU_CC_RSCC_XO_AON_CLK`) are passed through `qcom_cc_driver_data` so the shared probe logic can keep them on.

## Risks
- The driver encodes platform-specific frequency tables with no runtime derivation; a bad table entry can destabilize GMU/hub behavior.
- `gpu_cc_cx_gdsc` depends on `POLL_CFG_GDSCR` plus `gds_hw_ctrl`; mismatched hardware documentation would break status detection or retention handling.
- Several branch clocks use `BRANCH_HALT_VOTED` or `clk_branch2_aon_ops`, so software-visible enable state can differ from raw gate ownership expectations.
- Only the CX GDSC is modeled here; GX behavior is largely clock/reset-facing, so power sequencing assumptions rely on external GPU/GMU components.

## Test/build signals
- Build signals: successful compilation against the Glymur DT binding and Qualcomm clock framework types.
- Probe-time signals: `qcom_cc_probe()` should register the described clocks/GDSC/reset controller for `"qcom,glymur-gpucc"`.
- Runtime signals: GMU/hub clock rate changes should propagate through RCGs, critical CBCRs should remain on, and CX domain power transitions should succeed through the shared GDSC logic.
