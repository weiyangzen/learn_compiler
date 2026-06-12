# Research: sources/linux/drivers/clk/qcom/gpucc-sm8150.c

## Purpose
This driver provides the SM8150 GPU clock controller and also supports the SC8180X-compatible variant. It exports one Trion PLL, GMU and support clocks, resets, and CX/GX GDSCs.

## Important APIs/data structures
- `gpu_cc_pll1` is a Trion PLL configured via `clk_trion_pll_configure()`.
- `gpu_cc_gmu_clk_src` has at least two frequency-table variants, with `ftbl_gpu_cc_gmu_clk_src_sc8180x` selected dynamically for SC8180X.
- `gpu_cc_sm8150_clocks`, `gpu_cc_sm8150_resets`, `gpu_cc_sm8150_gdscs`, and `gpu_cc_sm8150_desc` form the exported descriptor payload.
- The match table includes both `qcom,sc8180x-gpucc` and `qcom,sm8150-gpucc`.
- Reset coverage includes CX, GMU, GX, SPDM, and XO.

## Control flow
Static declarations define the clock tree and power/reset resources. `gpu_cc_sm8150_probe()` maps the controller, checks whether the bound node is `qcom,sc8180x-gpucc`, and if so rewires `gpu_cc_gmu_clk_src.freq_tbl` to the SC8180X-specific frequency table. It then programs the Trion PLL and registers the resources using `qcom_cc_really_probe()`.

## Dependencies
- Linux clock framework and regmap.
- Qualcomm Trion PLL support plus common CC, branch, RCG, GDSC, and reset helpers.
- Device-tree bindings from `dt-bindings/clock/qcom,gpucc-sm8150.h`.

## Integration points
- Device tree may bind either SM8150 or SC8180X; the compatibility affects GMU rate policy.
- Consumers of GMU clocks depend on the runtime-selected frequency table.
- Power integration uses CX/GX GDSCs, and reset consumers use the exported BCRs.
- The use of `of_device_is_compatible()` means variant behavior is encoded in probe rather than separate descriptors.

## Risks
- The probe mutates a global RCG frequency-table pointer based on compatibility, which is acceptable for single-instance systems but not inherently multi-instance safe.
- Only one local PLL is modeled, so many rates depend on external parents or fewer local alternatives than in later SoCs.
- Variant-specific frequency behavior is easy to miss because the rest of the descriptor is shared.
- There is no runtime PM handling, so accessibility of the block is assumed.

## Test/build signals
- Build signal: standard platform module with GPL v2 licensing.
- Runtime signal: successful probe requires mapping, optional SC8180X table swap, Trion PLL programming, and descriptor registration.
- The dual-compatible match table is the key indicator that real-hardware testing should cover both SM8150 and SC8180X behavior.
