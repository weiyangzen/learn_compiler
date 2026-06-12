# Research: sources/linux/include/dt-bindings/clock/mt2701-clk.h

**Purpose:** Defines MediaTek MT2701 device-tree clock IDs across PLL, top, memory, infrastructure, peripheral, audio, multimedia, video, networking, GPU, and BDP domains.

**Important APIs/data structures:** Major namespaces include `CLK_TOP_*`, `CLK_APMIXED_*`, `CLK_DDRPHY_*`, `CLK_INFRA_*`, `CLK_PERI_*`, `CLK_AUD_*`, `CLK_MM_*`, `CLK_IMG_*`, `CLK_VDEC_*`, `CLK_HIFSYS_*`, `CLK_ETHSYS_*`, `CLK_G3DSYS_*`, and `CLK_BDP_*`. `*_NR` or `*_NR_CLK` markers provide range endpoints.

**Control flow:** The file is macro-only. DTS consumers select a provider phandle and one of these IDs; clock drivers map the ID to a clock descriptor.

**Dependencies:** It is standalone and protected by `_DT_BINDINGS_CLK_MT2701_H`.

**Integration points:** It is the binding surface for MT2701 clocks used by audio, display, image, video decode, Ethernet, high-speed interfaces, GPU, and Blu-ray/DVD processing blocks.

**Risks:** Several ranges begin at `1` or have provider-local numbering conventions, so direct array indexing must match driver expectations. `BDP` and audio ranges are large enough to make off-by-one sentinel mistakes likely.

**Test/build signals:** MT2701 DTB builds and clock provider table sizes checked against the range-ending macros provide the best signals.
