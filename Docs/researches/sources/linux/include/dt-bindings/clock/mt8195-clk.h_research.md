# Research: sources/linux/include/dt-bindings/clock/mt8195-clk.h

**Purpose:** Provides the MediaTek MT8195 device-tree clock ID catalog for a large application-processor clock topology.

**Important APIs/data structures:** The file defines large sets for `CLK_TOP_*`, `CLK_INFRA_*`, `CLK_APMIXED_*`, `CLK_SCP_ADSP_*`, `CLK_PERI_*`, `CLK_IMP_*`, `CLK_MFG_*`, `CLK_VPP*_*`, `CLK_WPE_*`, `CLK_IMG*_*`, `CLK_IPE_*`, `CLK_CAM*`, `CLK_CCU_*`, `CLK_VDEC_*`, `CLK_VENC_*`, `CLK_VDO*_*`, and related media/display domains.

**Control flow:** The header contains only preprocessor constants. Runtime behavior is determined by provider drivers using these IDs.

**Dependencies:** It has no includes and is protected by `_DT_BINDINGS_CLK_MT8195_H`.

**Integration points:** It is the shared binding surface for MT8195 top-level clocks, infra/peripheral gates, PLLs, I2C wrappers, GPU, image/camera, VPP/WPE/IPE, codecs, and dual display/video output systems.

**Risks:** This is a very large ABI file, so accidental renumbering, stale `*_NR_CLK`, or mixing VPP/VDO/WPE subdomains can break many consumers. Names are similar to MT8188, but values and ranges must remain SoC-specific.

**Test/build signals:** MT8195 DTB builds, clock driver compilation, and automated checks comparing descriptor array sizes to `*_NR_CLK` values are important.
