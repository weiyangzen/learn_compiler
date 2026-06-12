# Research: sources/linux/include/dt-bindings/clock/mt8183-clk.h

**Purpose:** Defines MediaTek MT8183 clock IDs for PLL, top, camera, infra, peripheral, GPU, image, multimedia, video codec, audio, IPU, and MCU clock providers.

**Important APIs/data structures:** The header exports `CLK_APMIXED_*`, `CLK_TOP_*`, `CLK_CAM_*`, `CLK_INFRA_*`, `CLK_PERI_*`, `CLK_MFG_*`, `CLK_IMG_*`, `CLK_MM_*`, `CLK_VDEC_*`, `CLK_VENC_*`, `CLK_AUDIO_*`, `CLK_IPU_*`, and `CLK_MCU_*` macros. Each provider range has an explicit terminal count.

**Control flow:** There is no control flow. IDs are resolved at compile time and interpreted by clock providers at runtime.

**Dependencies:** The file has no includes and is protected by `_DT_BINDINGS_CLK_MT8183_H`.

**Integration points:** It binds MT8183 multimedia, camera, AI/IPU, audio, MCU, and general bus/peripheral clocks to device-tree consumers.

**Risks:** IPU-related groups are split across connection, ADL, and core providers, all using small local ranges. Using the right provider phandle is required to disambiguate identical numeric IDs.

**Test/build signals:** MT8183 DTB builds, clock driver compilation, and descriptor count validation against each `*_NR_CLK` value are relevant.
