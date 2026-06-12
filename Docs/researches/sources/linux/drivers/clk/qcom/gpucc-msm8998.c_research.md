# Research: sources/linux/drivers/clk/qcom/gpucc-msm8998.c

## Purpose
This file implements the MSM8998 GPU clock controller. It exposes one Fabia PLL with an even post-divider, multiple RCG roots for graphics and support clocks, reset lines, and CX/GX GDSCs so the Adreno block can receive graphics, timer, RBCPR, and isense clocks.

## Important APIs/data structures
- `gpucc_cxo_clk` routes XO through a branch and marks it `CLK_IS_CRITICAL`, making XO delivery part of the GPUCC block itself.
- `gpupll0` and `gpupll0_out_even` form the local PLL source used by `gfx3d_clk_src`.
- `rbcpr_clk_src`, `gfx3d_clk_src`, `rbbmtimer_clk_src`, and `gfx3d_isense_clk_src` are `struct clk_rcg2` roots with per-clock frequency tables.
- `gpu_cx_gdsc` and `gpu_gx_gdsc` model the two GPU power domains; GX includes reset, CXC, clamp, retention, and no-retention-peripheral behavior flags.
- `gpucc_msm8998_clocks`, `gpucc_msm8998_resets`, `gpucc_msm8998_gdscs`, and `gpucc_msm8998_desc` are the tables passed into the common Qualcomm CC registration path.
- Probe uses low-level `regmap_write_bits()` for two hardware workarounds before calling `qcom_cc_really_probe()`.

## Control flow
The file first defines the static clock topology: XO branch, PLL, post-divider, parent maps, RCGs, branches, GDSCs, reset map, and descriptor. `gpucc_msm8998_probe()` maps the register space with `qcom_cc_map()`, then applies two direct register tweaks on the `gfx3d_clk` enable register: one forces peripheral logic on to avoid performance counter corruption, and one adjusts the GPU droop detector to reduce leakage. After those writes it calls `qcom_cc_really_probe()` to register the clocks, resets, and GDSCs. Binding happens via the `qcom,msm8998-gpucc` compatible string.

## Dependencies
- Linux clock and regmap infrastructure.
- Qualcomm CC helper layer from `common.h`.
- Qualcomm PLL helpers from `clk-alpha-pll.h`.
- GDSC and reset support from `gdsc.h` and `reset.h`.
- Device-tree definitions from `dt-bindings/clock/qcom,gpucc-msm8998.h`.

## Integration points
- The driver expects parent clocks named `xo` and `gcc_gpu_gpll0_clk`.
- GPU consumers receive exported IDs such as `GFX3D_CLK`, `RBCPR_CLK`, and `RBBMTIMER_CLK`.
- Power-domain consumers integrate with `gpu_cx_gdsc` and `gpu_gx_gdsc`.
- Reset consumers use the BCR definitions for CX, GX, RBCPR, and isense blocks.

## Risks
- The two probe-time `regmap_write_bits()` workarounds are opaque and hardware-specific; a wrong register layout or reused code on another compatible would be dangerous.
- The file does not locally configure the PLL with an explicit `clk_*_configure()` call, so it assumes hardware defaults or framework behavior are sufficient for bring-up.
- `gpu_gx_gdsc` encodes nuanced retention behavior with `PWRSTS_RET` and `NO_RET_PERIPH`; power sequencing bugs here could be difficult to diagnose.
- `gpucc_cxo_clk` is critical, so parent or enable issues can affect early GPU clock tree stability system-wide.

## Test/build signals
- Build signal: platform driver metadata is complete and uses `MODULE_LICENSE("GPL v2")`; compilation requires MSM8998 dt-bindings and Qualcomm CC support.
- Runtime signal: a successful probe maps registers, performs the two workaround writes, and registers the descriptor with `qcom_cc_really_probe()`.
- The file exposes both reset and GDSC tables, indicating hardware bring-up depends on power-domain and reset integration, not clocks alone.
