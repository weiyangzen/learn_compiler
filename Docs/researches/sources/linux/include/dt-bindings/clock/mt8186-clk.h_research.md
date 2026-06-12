# Research: sources/linux/include/dt-bindings/clock/mt8186-clk.h

**Purpose:** Supplies MediaTek MT8186 clock IDs for MCU, top, infra, PLL, I2C wrapper, GPU, multimedia, WPE, image, codec, camera, MDP, and IPE domains.

**Important APIs/data structures:** Major groups include `CLK_MCU_*`, `CLK_TOP_*`, `CLK_INFRA_*`, `CLK_APMIXED_*`, `CLK_IMP_*`, `CLK_MFG_*`, `CLK_MM_*`, `CLK_WPE_*`, `CLK_IMG1_*`, `CLK_IMG2_*`, `CLK_VDEC_*`, `CLK_VENC_*`, `CLK_CAM*`, `CLK_MDP_*`, and `CLK_IPE_*`.

**Control flow:** The header has no executable logic. It defines numeric IDs for clock specifiers and provider tables.

**Dependencies:** It has no includes and uses `_DT_BINDINGS_CLK_MT8186_H`.

**Integration points:** It connects MT8186 low-level CPU/MCU selection clocks, top muxes, infrastructure gates, image/media pipelines, camera raw blocks, video codecs, and MDP/IPE processing to the clock framework.

**Risks:** Camera domains are split into main and RAWA/RAWB providers, and image domains are split into IMGSYS1 and IMGSYS2. Confusing those domains can select the wrong local ID while still compiling.

**Test/build signals:** MT8186 DTB compilation and provider table length checks against all `*_NR_CLK` macros should catch most integration mistakes.
