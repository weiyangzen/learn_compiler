# Research: sources/linux/include/dt-bindings/clock/mediatek,mt8365-clk.h

**Purpose:** Supplies the device-tree clock IDs for MediaTek MT8365 clock controllers. It lets DTS files reference PLL, top, infrastructure, peripheral, media, video, camera, and APU clocks by stable symbolic names.

**Important APIs/data structures:** The header defines `CLK_TOP_*`, `CLK_IFR_*`, `CLK_PERI_*`, `CLK_APMIXED_*`, `CLK_GCE_*`, `CLK_AUD_*`, `CLK_MIPI_*`, `CLK_MCU_*`, `CLK_MFG_*`, `CLK_MM_*`, `CLK_CAM_*`, `CLK_VDEC_*`, `CLK_VENC_*`, and `CLK_APU_*` constants. Several groups end with `*_NR_CLK` counts.

**Control flow:** There is no function logic. The constants are resolved by the preprocessor and then interpreted by device-tree and clock framework consumers.

**Dependencies:** The file is standalone and guarded by `_DT_BINDINGS_CLK_MT8365_H`.

**Integration points:** It links MT8365 clock provider nodes for topckgen, infra, peri, audio, MIPI CSI, MCU/GPU, display, image, video codec, and AI processing domains to downstream device nodes.

**Risks:** Because the same integer value can appear in separate providers, moving a macro between groups or using it with the wrong phandle can misconfigure clocks. The APU and multimedia domains are especially sensitive to stale table counts.

**Test/build signals:** Kernel build, dtbs_check for MT8365 boards, and driver descriptor count checks against the `*_NR_CLK` macros are the relevant signals.
