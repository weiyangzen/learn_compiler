# Research: sources/linux/drivers/clk/mediatek/clk-mt6779.c

## Purpose
This file is the main MT6779 clock driver for the top clock generator, apmixed PLL block, and a separate infracfg_ao gate provider. It defines the SoC-wide parent tree that downstream MT6779 blocks consume through named parents such as `axi_sel`, `mm_sel`, `venc_sel`, and `vdec_sel`.

## Important APIs and data structures
- `struct mtk_fixed_clk top_fixed_clks[]` exposes the base 26 MHz fixed source.
- `struct mtk_fixed_factor top_divs[]` builds a large derived tree from PLL outputs and oscillator inputs.
- `struct mtk_mux top_muxes[]` and `struct mtk_composite top_aud_muxes[]` describe register-backed muxes and audio composites.
- `struct mtk_gate infra_clks[]` and `struct mtk_gate apmixed_clks[]` describe simple gate providers for infracfg_ao and apmixed.
- `struct mtk_pll_data plls[]` defines ARM, CCI, main, univ, MFG, MSDC, TVD, ADSP, MM, and audio PLLs.
- `clk_mt6779_apmixed_probe()`, `clk_mt6779_top_probe()`, and `clk_mt6779_probe()` are the main registration entry points.
- `struct mtk_clk_desc infra_desc` feeds the separate infra platform driver through `mtk_clk_simple_probe()`.

## Control flow
`clk_mt6779_init()` registers two platform drivers during `arch_initcall()`: one dispatch driver for `mediatek,mt6779-apmixed` and `mediatek,mt6779-topckgen`, and one simple infra driver for `mediatek,mt6779-infracfg_ao`. The dispatch driver looks up a function pointer from the OF match table and calls either `clk_mt6779_apmixed_probe()` or `clk_mt6779_top_probe()`. The apmixed probe allocates onecell storage, registers PLLs and always-on apmixed gates, then publishes a clock provider. The top probe maps registers, allocates onecell storage, registers fixed clocks, fixed factors, muxes, audio composites, and audio dividers, then publishes the provider. The infra node is handled separately by `mtk_clk_simple_probe()` using `infra_desc`.

## Dependencies
The file depends on the common MediaTek clock framework in `clk-mtk.h`, gate helpers in `clk-gate.h`, mux helpers in `clk-mux.h`, and PLL helpers in `clk-pll.h`. It also depends on the MT6779 clock ID definitions from `dt-bindings/clock/mt6779-clk.h`, Linux platform-device and OF infrastructure, and the generic onecell clock provider API.

## Integration points
The top-level clock names exported here are consumed by other MT6779 block drivers through parent-name strings, especially the MM, camera, DSP, audio, UFS, USB, and multimedia domains. The separate `mediatek,mt6779-infracfg_ao` compatible integrates with the generic simple-probe path rather than the custom dispatch path. The driver is early enough in boot to act as the root clock provider for multiple later subsystems.

## Risks
This file hardcodes a very large parent graph with many name-based dependencies; a typo in a parent string or clock ID would silently break downstream consumers. Several muxes are marked critical, so misprogramming them can hang the SoC bus or always-on firmware blocks. The custom probe functions do not perform explicit unwind on every successful partial registration path, so failures rely on framework behavior and could leak state in unusual probe-error sequences.

## Test and build signals
Build confidence comes from successful compilation against the MT6779 dt-binding header and the MediaTek common clock helpers. Runtime signal is whether `of_clk_add_hw_provider()` succeeds for the apmixed, topckgen, and infracfg_ao nodes and whether dependent device-tree users can resolve parents like `axi_sel`, `sspm_sel`, and `spm_sel` during boot.
