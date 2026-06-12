# Research: sources/linux/include/dt-bindings/clock/mt8167-clk.h

**Purpose:** Extends the MT8516 clock binding for MT8167-specific PLL, top, GPU, multimedia, image, and video decode clocks.

**Important APIs/data structures:** The file includes `mt8516-clk.h` and then adds offsets relative to inherited `CLK_APMIXED_NR_CLK` and `CLK_TOP_NR_CLK`. It defines `CLK_APMIXED_*`, `MT8167_CLK_APMIXED_NR_CLK`, additional `CLK_TOP_*` and `MT8167_CLK_TOP_NR_CLK`, plus local `CLK_MFG_*`, `CLK_MM_*`, `CLK_IMG_*`, and `CLK_VDEC_*` ranges.

**Control flow:** There is no runtime logic. The only compile-time behavior is extending inherited macro ranges with arithmetic expressions.

**Dependencies:** This header depends directly on `<dt-bindings/clock/mt8516-clk.h>` and is guarded by `_DT_BINDINGS_CLK_MT8167_H`.

**Integration points:** It bridges MT8516-compatible base clocks with MT8167 display, HDMI/LVDS, GPU, image, and video decode additions.

**Risks:** Because IDs are computed from MT8516 `*_NR_CLK` sentinels, changing the base header changes MT8167 numeric values. Driver arrays must use the MT8167-specific terminal macros for extended providers.

**Test/build signals:** Build both MT8516 and MT8167 users, compile MT8167 DTBs, and verify inherited plus extended ID ranges remain aligned.
