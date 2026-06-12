# Research: sources/linux/include/dt-bindings/clock/mt8192-clk.h

**Purpose:** Defines MediaTek MT8192 clock IDs across top, infra, peri, PLL, SCP/ADSP, I2C wrappers, audio, MSDC, GPU, multimedia, image, video, camera, IPE, MDP, and related domains.

**Important APIs/data structures:** Dominant namespaces are `CLK_TOP_*`, `CLK_INFRA_*`, `CLK_PERI_*`, `CLK_APMIXED_*`, `CLK_SCP_ADSP_*`, `CLK_IMP_*`, `CLK_AUD_*`, `CLK_MSDC_*`, `CLK_MFG_*`, `CLK_MM_*`, `CLK_IMG*_*`, `CLK_VDEC_*`, `CLK_VENC_*`, `CLK_CAM*`, `CLK_IPE_*`, and `CLK_MDP_*`.

**Control flow:** There is no executable flow. The constants form the stable integer ABI for DTS and driver clock descriptor lookup.

**Dependencies:** It is standalone and guarded by `_DT_BINDINGS_CLK_MT8192_H`.

**Integration points:** It links MT8192 compute, peripheral, storage, audio, camera, display, image, media data path, and codec clock controllers to consumers.

**Risks:** The header has many small provider-local I2C wrapper and media subdomain ranges, so wrong provider selection is a real risk. Descriptor arrays must track every `*_NR_CLK` terminal value.

**Test/build signals:** Build MT8192 DTBs and clock drivers; validate all provider tables against their range endings.
