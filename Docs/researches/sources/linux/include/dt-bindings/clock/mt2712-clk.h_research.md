# Research: sources/linux/include/dt-bindings/clock/mt2712-clk.h

**Purpose:** Supplies the MediaTek MT2712 clock binding IDs for DTS and clock-provider drivers.

**Important APIs/data structures:** The file defines `CLK_APMIXED_*`, `CLK_TOP_*`, `CLK_INFRA_*`, `CLK_PERI_*`, `CLK_MCU_*`, `CLK_MFG_*`, `CLK_MM_*`, `CLK_IMG_*`, `CLK_BDP_*`, `CLK_VDEC_*`, `CLK_VENC_*`, and `CLK_JPGDEC_*` constants. Top clock and multimedia/display IDs dominate the file.

**Control flow:** There is no runtime flow. The preprocessor constants form the lookup contract between device tree and clock descriptor arrays.

**Dependencies:** The header has no nested includes and uses `_DT_BINDINGS_CLK_MT2712_H`.

**Integration points:** It connects MT2712 PLLs, top muxes, infra/peripheral gates, MCU/GPU clocks, display/media clocks, image processing, BDP, video codec, and JPEG decode clocks to consumers.

**Risks:** Provider-local ranges reuse low integer values, so phandle/provider context is mandatory. Adding clocks without adjusting `*_NR_CLK` values can leave driver arrays undersized.

**Test/build signals:** Build MT2712 clock drivers and DTBs; compare driver descriptor counts with every range sentinel.
