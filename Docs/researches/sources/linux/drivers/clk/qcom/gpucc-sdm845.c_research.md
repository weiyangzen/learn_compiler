# Research: sources/linux/drivers/clk/qcom/gpucc-sdm845.c

## Purpose
This driver provides a minimal GPU clock controller for SDM845. It exports one Fabia PLL, a GMU clock source and branches, a CXO branch, and the GPU CX/GX power domains.

## Important APIs/data structures
- `gpu_cc_pll1` is the only local PLL and is configured with `gpu_cc_pll1_config`.
- `gpu_cc_gmu_clk_src` is the main `struct clk_rcg2` root and can source GMU clocks from TCXO, GPLL0 main/div, or the local PLL.
- `gpu_cc_sdm845_clocks` exports only four clocks: CXO, CX GMU, GMU source, and PLL1.
- `gpu_cx_gdsc` and `gpu_gx_gdsc` describe the two GPU power domains; GX uses `CLAMP_IO | AON_RESET | POLL_CFG_GDSCR`.
- `gpu_cc_sdm845_desc` carries clocks and GDSCs but no reset table.

## Control flow
The file declares the static topology, then `gpu_cc_sdm845_probe()` maps the controller registers with `qcom_cc_map()`, programs `gpu_cc_pll1` using `clk_fabia_pll_configure()`, writes recommended wake/sleep values into the CX GMU branch register, and calls `qcom_cc_really_probe()` to register the clocks and GDSCs.

## Dependencies
- Linux clock-provider, platform, and regmap APIs.
- Qualcomm common clock framework, Fabia PLL support, branch/RCG helpers, and GDSC support.
- Device-tree bindings from `dt-bindings/clock/qcom,gpucc-sdm845.h`.

## Integration points
- Device tree must provide the TCXO and GCC GPU GPLL parent clocks using the firmware names embedded in `gpu_cc_parent_data_0`.
- Consumers bind to the small exported clock surface through the SDM845 dt-binding IDs.
- Power management integrates through CX and GX GDSCs.
- GMU reliability depends on the probe-time wake/sleep register programming.

## Risks
- The driver exports a very small resource set, so any later hardware usage beyond GMU/CXO would require source changes.
- No reset map is modeled, which may hide reset dependencies during debugging.
- The wake/sleep tuning is hard-coded and undocumented beyond a short comment.
- A single local PLL means the file depends more directly on external GPLL inputs than the newer dual-PLL controllers.

## Test/build signals
- Build signal: standard platform module with GPL v2 licensing.
- Runtime signal: successful probe requires mapping, PLL programming, GMU register tuning, and descriptor registration.
- Comparing this file to SC7180 shows a similar compact control style, but SDM845 uses a static PLL config rather than constructing one in probe.
