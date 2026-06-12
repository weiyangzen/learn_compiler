# Research: sources/linux/include/dt-bindings/clock/mt8173-clk.h

**Purpose:** Provides MediaTek MT8173 clock IDs for top, PLL, infra, peripheral, image, multimedia, video decode, video encode, and lightweight video encode systems.

**Important APIs/data structures:** Namespaces include `CLK_TOP_*`, `CLK_APMIXED_*`, `CLK_INFRA_*`, `CLK_PERI_*`, `CLK_IMG_*`, `CLK_MM_*`, `CLK_VDEC_*`, `CLK_VENC_*`, and `CLK_VENCLT_*`, with range-ending `*_NR_CLK` macros.

**Control flow:** No executable logic exists. The constants are the binding contract between DTS clock cells and provider lookup tables.

**Dependencies:** It is standalone and guarded by `_DT_BINDINGS_CLK_MT8173_H`.

**Integration points:** It links MT8173 clock generation, PLLs, infra/peripheral gates, display, image, and codec blocks to the common clock framework.

**Risks:** Some public IDs intentionally skip values or start from `1`, reflecting existing ABI. Video encoder and lightweight encoder ranges are separate and should not be merged.

**Test/build signals:** Compile MT8173 DTBs and clock drivers, and validate provider arrays against `*_NR_CLK` sentinels.
