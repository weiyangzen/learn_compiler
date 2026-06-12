# Research: sources/linux/drivers/clk/qcom/gpucc-sc7180.c

## Purpose
This driver provides a compact GPU clock controller for SC7180. It exposes one Fabia PLL, a GMU root clock, a handful of support branches, and two GDSCs, enough to power and clock the GPU/GMU complex without the larger hub-style topology seen on newer SoCs.

## Important APIs/data structures
- `gpu_cc_pll1` is the only local PLL and is programmed during probe with a stack-allocated `alpha_pll_config`.
- `gpu_cc_gmu_clk_src` is the sole `struct clk_rcg2` root and chooses between TCXO, GPLL0 main, GPLL0 div, and the local PLL.
- `gpu_cc_sc7180_clocks` exports only seven clocks: CXO, CRC AHB, CX GMU, CX SNOC DVM, CXO AON, GMU source, and PLL1.
- `cx_gdsc` and `gx_gdsc` model the power domains; GX uses `CLAMP_IO` and a no-op GX power-on callback.
- `gpu_cc_sc7180_desc` is small and contains no reset table.

## Control flow
The file declares the static clock tree and GDSCs, then `gpu_cc_sc7180_probe()` maps the register range, builds a one-off `gpu_cc_pll_config` for a 360 MHz Fabia PLL output, programs `gpu_cc_pll1` with `clk_fabia_pll_configure()`, and writes recommended GMU wake/sleep values into the CX GMU branch register with `regmap_update_bits()`. It then registers the clocks and GDSCs using `qcom_cc_really_probe()`.

## Dependencies
- Linux clock-provider, platform, and regmap APIs.
- Qualcomm alpha PLL, branch, RCG, GDSC, and common CC helpers.
- SC7180 device-tree clock bindings from `dt-bindings/clock/qcom,gpucc-sc7180.h`.

## Integration points
- Device tree must provide the parent clocks by firmware names such as `bi_tcxo`, `gcc_gpu_gpll0_clk_src`, and `gcc_gpu_gpll0_div_clk_src`.
- Consumers use the limited SC7180 GPUCC clock ID set; there are no locally described resets.
- Power management integrates through the CX and GX GDSCs.
- The GMU wake/sleep recommendation is encoded locally and is part of successful GMU integration.

## Risks
- The PLL configuration is built inline in probe instead of being declared statically, which makes it easier to diverge from related SoCs during maintenance.
- The lack of a reset table means reset sequencing must live elsewhere or not be needed; that assumption should be checked when debugging bring-up.
- Only a small clock surface is exposed, so later hardware features may require source changes rather than descriptor updates.
- Register programming for GMU wake/sleep is hard-coded to offset `0x1098`.

## Test/build signals
- Build signal: standard platform driver with GPL v2 licensing.
- Runtime signal: successful probe requires register mapping, Fabia PLL programming, and GMU wake/sleep register programming before registration.
- The file’s small descriptor and absence of resets make it a useful baseline for comparing more complex GPUCC generations.
