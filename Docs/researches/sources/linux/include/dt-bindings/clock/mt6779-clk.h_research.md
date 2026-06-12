# Research: sources/linux/include/dt-bindings/clock/mt6779-clk.h

**Purpose:** Provides MediaTek MT6779 clock IDs for device tree and clock controller drivers.

**Important APIs/data structures:** The exported constants cover `CLK_TOP_*`, `CLK_APMIXED_*`, `CLK_CAM_*`, `CLK_INFRA_*`, `CLK_MFGCFG_*`, `CLK_IMG_*`, `CLK_IPE_*`, `CLK_MM_*`, `CLK_VDEC_*`, `CLK_VENC_*`, and `CLK_AUD_*`. Infra and top clock IDs are the largest groups.

**Control flow:** The header contains only macro definitions. Runtime behavior is in the clock providers that interpret these IDs.

**Dependencies:** It has no includes and is guarded by `_DT_BINDINGS_CLK_MT6779_H`.

**Integration points:** It binds MT6779 top clocks, PLLs, camera, infra, GPU, image/IPE, multimedia, video codec, and audio clocks into DTS.

**Risks:** Some top IDs start at `1`, and local provider ranges can overlap numerically. The broad infra range makes stale DTS values hard to detect without provider-side validation.

**Test/build signals:** Compile MT6779 DTBs and clock drivers; verify each provider exports descriptors for all IDs through its terminal count macro.
