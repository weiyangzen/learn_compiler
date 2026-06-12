# Research: sources/linux/drivers/clk/mediatek/clk-mt6795-topckgen.c

## Purpose
This file is the MT6795 top clock generator driver. It creates the SoC’s root fixed clocks, fixed-factor clocks, mux tree, and audio divider/composite outputs that feed the rest of the MT6795 clock domains.

## Important APIs and data structures
- `fixed_clks[]` provides the base fixed sources for the top tree.
- `top_divs[]` derives a large fanout of fixed-factor clocks from PLL outputs.
- `top_muxes[]` encodes the main top-level functional muxes used by buses, multimedia, storage, USB, audio, and peripheral domains.
- `top_aud_divs[]` contains I2S selector muxes plus APLL divider/gate outputs.
- `struct mtk_clk_desc topck_desc` packages the full descriptor, including `clk_lock`.
- The driver binds `mediatek,mt6795-topckgen` and uses `mtk_clk_simple_probe()`.

## Control flow
There is no file-local custom probe. The common simple-probe helper reads `topck_desc` from the OF match data and registers fixed clocks, factor clocks, muxes, and composite audio dividers in one pass. The provider is then exposed through the generic MediaTek common clock path, and remove is handled by `mtk_clk_simple_remove()`.

## Dependencies
This file depends on `clk-gate.h`, `clk-mtk.h`, `clk-mux.h`, Linux platform-driver support, and the MT6795 clock binding header. It also relies on the shared MediaTek common-clock descriptor logic supporting mixed fixed, factor, mux, and composite entries in one descriptor.

## Integration points
Most other MT6795 clock files depend on parent names defined here, including `axi_sel`, `mm_sel`, `vdec_sel`, `venc_sel`, `uart_sel`, `spi_sel`, `aud_1_sel`, and `aud_2_sel`. Audio consumers also depend on the extra APLL divider outputs in `top_aud_divs[]`. This file is therefore the main source of parent-name contracts inside the MT6795 clock subsystem.

## Risks
The file is large and heavily string-linked, so incorrect parent names propagate subtle runtime failures across multiple blocks. Audio divider definitions add extra complexity because they mix muxing, gate bits, and divider fields, which are easier to misdescribe than simple factor clocks. Since the driver uses the generic probe path, logic errors tend to surface only when downstream clocks are requested.

## Test and build signals
Build success requires the mixed descriptor fields in `topck_desc` to remain compatible with the MediaTek helper layer. Runtime signals are successful provider publication and correct parent resolution for downstream MT6795 drivers, especially MM, VDEC, VENC, peripheral, and audio consumers.
