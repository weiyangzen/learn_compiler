# Research: sources/linux/include/dt-bindings/clock/mt6797-clk.h

**Purpose:** Defines device-tree clock IDs for the MediaTek MT6797 top, PLL, infra, image, multimedia, video decode, and video encode clock controllers.

**Important APIs/data structures:** The header provides `CLK_TOP_*`, `CLK_APMIXED_*`, `CLK_INFRA_*`, `CLK_IMG_*`, `CLK_MM_*`, `CLK_VDEC_*`, and `CLK_VENC_*` macros. Each subsystem has an associated range-ending count macro such as `CLK_*_NR`.

**Control flow:** There is no executable flow. The constants become integer IDs in compiled DTBs and driver lookup tables.

**Dependencies:** It has no nested includes and uses `_DT_BINDINGS_CLK_MT6797_H`.

**Integration points:** It exposes MT6797 PLLs, muxes, infra gates, image, display/multimedia, and codec clocks to Linux device-tree consumers.

**Risks:** The `CLK_TOP_MUX_*` IDs start at `1`, while other groups also use low local IDs. Misaligned `*_NR` values or wrong provider phandles can misbind clocks.

**Test/build signals:** MT6797 DTB builds and driver table coverage through the `*_NR` sentinels are the expected checks.
