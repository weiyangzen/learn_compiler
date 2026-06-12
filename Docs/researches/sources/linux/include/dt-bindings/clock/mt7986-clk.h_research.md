# Research: sources/linux/include/dt-bindings/clock/mt7986-clk.h

**Purpose:** Supplies MediaTek MT7986 device-tree clock IDs for PLL, top, infra, SGMII, and Ethernet clock providers.

**Important APIs/data structures:** Main namespaces are `CLK_APMIXED_*`, `CLK_TOP_*`, `CLK_INFRA_*`, `CLK_SGMII0_*`, `CLK_SGMII1_*`, and `CLK_ETH_*`. The IDs cover ARM/network PLLs, top-level muxes/dividers, infra gates, two SGMII blocks, and Ethernet/WED offload clocks.

**Control flow:** The header has no executable code. Its macros are consumed by DTS and by clock provider descriptor arrays.

**Dependencies:** It is standalone and protected by `_DT_BINDINGS_CLK_MT7986_H`.

**Integration points:** It integrates MT7986 router/networking clocks, including SGMII and Ethernet offload domains, with Linux device tree.

**Risks:** SGMII0 and SGMII1 have parallel local ID ranges, so wrong phandles can silently select the wrong lane. Ethernet offload clock names overlap conceptually with MT7988 but use different binding files.

**Test/build signals:** Compile MT7986 DTBs and clock drivers, and verify SGMII/Ethernet provider tables match their defined ranges.
