# Research: sources/linux/drivers/clk/qcom/gpucc-sm6125.c

## Purpose
This file implements the SM6125 GPU clock controller. It exports two aux2-oriented PLL outputs, GMU and GX graphics clocks, support branches, and CX/GX GDSCs for a simpler midrange GPU complex.

## Important APIs/data structures
- `gpu_cc_pll0_out_aux2` and `gpu_cc_pll1_out_aux2` are the exported PLL clock objects rather than full named PLL/main-output pairs; both use default alpha PLL ops with dynamic update support.
- `gpu_cc_gmu_clk_src` and `gpu_cc_gx_gfx3d_clk_src` are the main RCG roots.
- `gpu_cc_sm6125_clocks` exports AHB, APB, CX, GX, GMU, CXO, sleep, aux2 PLL outputs, and the HLOS SMMU vote clock.
- `gpu_cx_gdsc` and `gpu_gx_gdsc` are both modeled as votable domains without the more elaborate reset or clamp setup seen on other SoCs.
- `gpu_cc_sm6125_desc` contains clocks and GDSCs but no reset table.

## Control flow
The topology is declared statically. `gpu_cc_sm6125_probe()` maps the controller, programs both aux2 PLL outputs with `clk_alpha_pll_configure()`, applies GMU wake/sleep recommendations with the branch helper APIs, forces memory-core and peripheral-on behavior for `gpu_cc_gx_gfx3d_clk`, and then calls `qcom_cc_really_probe()` to register the resources.

## Dependencies
- Linux clock-provider, platform, and regmap APIs.
- Qualcomm alpha PLL, branch, RCG, divider, mux, PHY mux, GDSC, and common CC helpers.
- Device-tree bindings from `dt-bindings/clock/qcom,sm6125-gpucc.h`.

## Integration points
- Device tree must provide `qcom,sm6125-gpucc` and the referenced parent clocks.
- Consumers bind to the exported aux2 PLL outputs directly, which is slightly different from drivers exporting canonical `PLL0`/`PLL1`.
- Power integration occurs through the two GDSCs; there is no explicit reset integration.
- The GMU and GX graphics force settings are part of platform bring-up policy.

## Risks
- Exposing aux2 outputs instead of fuller PLL objects can make cross-SoC comparisons misleading and may constrain future frequency-routing changes.
- No reset table is present, so reset-related faults have to be managed outside this driver.
- GMU and GX graphics tuning again depends on probe-time helper calls, meaning correctness is partly hidden in side effects rather than declarative metadata.
- Simpler GDSC definitions may omit hardware nuance if later silicon revisions need more explicit sequencing.

## Test/build signals
- Build signal: standard module with GPL licensing.
- Runtime signal: successful probe requires both PLL outputs to configure and the branch helper-based tuning to complete before resource registration.
- The absence of resets and the simpler GDSC setup make this file useful as a contrast with the more feature-rich SM6115 and SM6375 GPUCC implementations.
