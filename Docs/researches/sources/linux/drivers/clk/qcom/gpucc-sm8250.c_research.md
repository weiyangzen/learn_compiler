# Research: sources/linux/drivers/clk/qcom/gpucc-sm8250.c

## Purpose
This driver registers the SM8250 GPU clock controller. It exports one Lucid PLL, GMU and support clocks, reset lines, and CX/GX GDSCs for a high-end GPU subsystem with relatively compact local control logic.

## Important APIs/data structures
- `gpu_cc_pll1` is a Lucid PLL programmed during probe.
- `gpu_cc_gmu_clk_src` is the central RCG root for GMU delivery.
- `gpu_cc_sm8250_clocks` includes AHB/APB, CX GMU, CX SNOC DVM, CXO AON, CXO, GMU source, GX GMU, PLL1, and the HLOS SMMU vote clock.
- `gpu_cc_sm8250_resets` covers ACD, CX, GFX3D AON, GMU, GX, and XO resets.
- `gpu_cc_sm8250_desc` is the registration descriptor for clocks, resets, and GDSCs.

## Control flow
The file statically declares its clock and power topology. `gpu_cc_sm8250_probe()` maps the registers, configures the Lucid PLL, computes the GMU wake/sleep mask using the local macros, writes those settings to register `0x1098`, and then registers the resources with `qcom_cc_really_probe()`.

## Dependencies
- Linux clock-provider, platform, and regmap APIs.
- Qualcomm Lucid PLL, branch, RCG, GDSC, reset, and common CC helpers.
- Device-tree bindings from `dt-bindings/clock/qcom,gpucc-sm8250.h`.

## Integration points
- Device tree must expose `qcom,sm8250-gpucc`.
- Consumers integrate with exported GMU, APB/AHB, SMMU vote, and reset IDs.
- Power sequencing uses CX/GX GDSCs.
- GMU stability depends on the probe-time wake/sleep register programming.

## Risks
- The driver has only one local PLL and a relatively small exported clock set compared with adjacent flagship generations, so extension likely requires source changes.
- Wake/sleep tuning is again encoded as raw register updates rather than helper abstractions.
- There is no runtime PM path, so probe assumes the block is always accessible.
- Reset exposure is broad, meaning mismatches between dt-bindings and hardware BCR offsets would have visible downstream impact.

## Test/build signals
- Build signal: standard GPL v2 platform driver.
- Runtime signal: mapping, PLL programming, GMU wake/sleep writes, and descriptor registration are the critical bring-up steps.
- The presence of the HLOS SMMU vote clock makes integration testing with GPU MMU clients relevant, not just GMU/GX blocks.
