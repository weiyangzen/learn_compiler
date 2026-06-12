# Research: sources/linux/include/dt-bindings/clock/mt6765-clk.h

**Purpose:** Defines MediaTek MT6765 clock IDs for fixed clocks, PLLs, top clocks, infra, audio, MIPI CSI, display, image, encoder, and camera domains.

**Important APIs/data structures:** Important namespaces include `CLK_TOP_*`, `CLK_APMIXED_*`, `CLK_IFR_*`, `CLK_AUDIO_*`, `CLK_MIPI0A_*`, `CLK_MM_*`, `CLK_IMG_*`, `CLK_VENC_*`, and `CLK_CAM*`. The header uses `*_NR_CLK` values to delimit provider ranges.

**Control flow:** No executable code is present. Constants are compile-time IDs used in DTS `clocks` properties and driver tables.

**Dependencies:** It is standalone and guarded by `_DT_BINDINGS_CLK_MT6765_H`.

**Integration points:** It links MT6765 core clock generation, infrastructure bus gates, audio, CSI receiver, display, image, video encoder, and camera clocks to device-tree consumers.

**Risks:** Camera-related IDs include both prefixed and shorter macro names, increasing ambiguity. Fixed clock and provider-local zero values must not be mixed across providers.

**Test/build signals:** MT6765 DTB compilation and clock driver table-count checks against `CLK_*_NR_CLK` are the key validation signals.
