# Research: sources/linux/drivers/clk/qcom/gpucc-kaanapali.c

## Purpose
This file registers the GPU clock controller for the Qualcomm Kaanapali platform. It serves the same role as the Glymur GPUCC driver but with a different PLL operating point, different available clocks, hardware-controlled RCG settings on key sources, and a slightly different always-on/critical-clock set.

## Important APIs/data structures
- PLL definition:
  `gpu_cc_pll0_config`, `gpu_cc_pll0`, and `gpu_cc_pll0_out_even` define a Taycan EKO T PLL with a 950 MHz base configuration.
- Parent/source descriptions:
  `gpu_cc_parent_map_0` and `gpu_cc_parent_data_0` combine `bi_tcxo`, local PLL outputs, and GPLL0 feeds.
- Frequency tables:
  `ftbl_gpu_cc_gmu_clk_src` and `ftbl_gpu_cc_hub_clk_src` capture the supported GMU and hub rates; both corresponding `clk_rcg2` instances set `hw_clk_ctrl = true`.
- Branch clocks:
  includes AHB, CX GMU, CXO, DEMET, DPM, GX GMU, hub AON/CX interface, memnoc gfx, and other GPU-local gates.
- Power domain:
  `gpu_cc_cx_gdsc` exposes the CX domain with `POLL_CFG_GDSCR | RETAIN_FF_ENABLE`.
- Registration tables:
  `gpu_cc_kaanapali_clocks[]`, `gpu_cc_kaanapali_gdscs[]`, `gpu_cc_kaanapali_resets[]`, `gpu_cc_kaanapali_driver_data`, and `gpu_cc_kaanapali_desc`.

## Control flow
The file is primarily a static hardware description consumed by shared Qualcomm clock infrastructure. `gpu_cc_kaanapali_probe()` directly forwards to `qcom_cc_probe(pdev, &gpu_cc_kaanapali_desc)`.

Through that descriptor, the common probe logic maps the register region, registers the PLL and post-divider, creates the source RCGs, publishes the branch clocks and reset-controller entries, and registers the CX GDSC power domain through shared GDSC support.

Compared with Glymur, the Kaanapali description explicitly marks `gpu_cc_gmu_clk_src` and `gpu_cc_hub_clk_src` as hardware-clock-controlled, indicating that rate/programming handoff to hardware is part of the platform contract instead of being purely software-driven.

## Dependencies
- Linux platform/regmap/common-clock infrastructure.
- Qualcomm clock framework headers and helpers from `common.h`, `clk-alpha-pll.h`, `clk-branch.h`, `clk-rcg.h`, `clk-regmap*.h`, `gdsc.h`, and `reset.h`.
- DT binding IDs from `dt-bindings/clock/qcom,kaanapali-gpucc.h`.

## Integration points
- Device tree compatible string: `"qcom,kaanapali-gpucc"`.
- Exports the platform's GPU clock IDs, reset lines, and one CX power domain to downstream GPU/GMU consumers.
- `use_rpm = true` integrates it with the Qualcomm shared RPM-backed probe path.
- Driver data marks critical CBCRs such as `GPU_CC_CXO_AON_CLK` and `GPU_CC_RSCC_HUB_AON_CLK` so probe-time code can preserve them.

## Risks
- Hardware-controlled RCGs (`hw_clk_ctrl = true`) introduce tighter coupling between Linux-visible source programming and autonomous hardware behavior.
- The file exposes fewer clocks than Glymur; consumers assuming a common superset across platforms can mis-handle missing IDs.
- The `gpu_cc_cx_gdsc` wait values differ slightly from Glymur (`clk_dis_wait_val = 0x8` instead of `0xf`), so copying settings between platforms would be unsafe.
- Many clocks use voted halt semantics, which can complicate debugging if enable status is shared with firmware or other masters.

## Test/build signals
- Build signals: successful compile with the Kaanapali DT binding and shared Qualcomm clock framework.
- Probe-time signals: `qcom_cc_probe()` should complete for `"qcom,kaanapali-gpucc"` and register clocks/resets/GDSC.
- Runtime signals: GMU and hub source clocks should accept supported frequencies, critical clocks should stay enabled, and CX power-domain transitions should complete without GDSC polling warnings.
