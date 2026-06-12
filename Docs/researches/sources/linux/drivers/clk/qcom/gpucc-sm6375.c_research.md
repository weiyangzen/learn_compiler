# Research: sources/linux/drivers/clk/qcom/gpucc-sm6375.c

## Purpose
This driver implements the SM6375 GPU clock controller. It resembles SM6115/SM6125 in broad structure but adds runtime PM, dual Lucid PLLs, explicit SNOC DVM parent binding, reset coverage for ACD-related blocks, and more assertive GX GDSC reset handling.

## Important APIs/data structures
- `gpucc_pll0` and `gpucc_pll1` are Lucid PLLs configured during probe.
- `gpucc_cx_snoc_dvm_clk` is a branch whose parent is an external DT clock `DT_GCC_GPU_SNOC_DVM_GFX_CLK`, unlike purely local roots.
- `gpu_gx_gdsc` references three resets (`GPU_GX_BCR`, `GPU_ACD_BCR`, `GPU_GX_ACD_MISC_BCR`) and uses `CLAMP_IO | SW_RESET | AON_RESET`.
- `gpucc_sm6375_clocks`, `gpucc_sm6375_resets`, `gpucc_sm6375_gdscs`, and `gpucc_sm6375_desc` define the exported resources.
- Probe uses runtime PM helpers before mapping and configuration.

## Control flow
The file declares the topology, then `gpucc_sm6375_probe()` enables runtime PM, resumes the device, maps the register block, and programs both Lucid PLLs. It then calls `qcom_cc_really_probe()` and drops the runtime PM reference. Unlike some related drivers, it does not perform extra wake/sleep or force-peripheral writes after PLL setup.

## Dependencies
- Linux runtime PM, clock-provider, platform, and regmap APIs.
- Qualcomm Lucid PLL, branch, RCG, divider, mux, PHY mux, GDSC, reset, and common CC helpers.
- Device-tree bindings from `dt-bindings/clock/qcom,sm6375-gpucc.h`.

## Integration points
- Device tree must provide the GPUCC node and the external SNOC DVM parent clock referenced by index.
- Consumers integrate with the exported graphics, GMU, CXO, PLL, and sleep clocks plus the reset IDs.
- Power-domain integration is significant because GX reset behavior is encoded directly into the GDSC object.
- Runtime PM must succeed before the clock-controller block can be touched.

## Risks
- The driver mutates hardware only after runtime resume, so PM ordering bugs can masquerade as clock-controller failures.
- External-parent dependence on `DT_GCC_GPU_SNOC_DVM_GFX_CLK` increases coupling to the GCC description.
- GX GDSC reset sequencing is more complex than simpler drivers and could regress if reset IDs change.
- The absence of extra GMU wake/sleep tuning compared with related SoCs may reflect hardware differences or a missing workaround.

## Test/build signals
- Build signal: requires runtime PM and the full Qualcomm GPUCC helper stack.
- Runtime signal: successful probe resumes the device, programs both PLLs, registers resources, and releases PM usage cleanly.
- The richer GX reset configuration is a strong sign that power-domain validation is especially important on this SoC.
