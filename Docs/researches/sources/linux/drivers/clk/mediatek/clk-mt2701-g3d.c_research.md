# Research: sources/linux/drivers/clk/mediatek/clk-mt2701-g3d.c

## Purpose
This is the MT2701 GPU clock driver for the G3DSYS block. It exposes a minimal clock domain centered on the `g3d_core` gate and associates that domain with a simple reset bank.

## Important APIs/Data Structures
The key structures are `g3d_cg_regs`, the small `g3d_clks[]` array, `clk_rst_desc`, and `g3d_desc`. The lone real gate uses `mtk_clk_gate_ops_setclr`, meaning enable/disable follows normal set/clear register semantics.

## Control Flow
Probe matches `mediatek,mt2701-g3dsys` and hands `g3d_desc` to `mtk_clk_simple_probe()`. That common helper registers the onecell provider and the reset controller declared in the descriptor; removal is delegated to `mtk_clk_simple_remove()`.

## Dependencies
It depends on shared gate registration helpers and on `mfg_sel` from the MT2701 top clock tree as the parent for `g3d_core`. Reset numbering comes from the shared `MTK_RST_SIMPLE` convention in the generic MediaTek reset helper.

## Integration Points
The GPU block integrates into the wider MT2701 clock tree through `mfg_sel`. Because reset support is embedded in the same descriptor, GPU consumers likely depend on this driver for both clock enable and basic hardware reset sequencing.

## Risks
The domain is tiny, so any parent-clock error directly impacts the entire GPU block. Since there is only one functional gate, misconfigured resets or gate polarity can look like a total GPU bring-up failure rather than a narrow clock issue.

## Test/Build Signals
The main signals are successful onecell provider registration and working reset-controller publication. GPU consumers acquiring `g3d_core` and toggling the reset bank are the practical runtime validation path.
