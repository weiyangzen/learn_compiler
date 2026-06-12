# Research: sources/linux/include/dt-bindings/clock/mt7622-clk.h

**Purpose:** Provides MediaTek MT7622 device-tree clock IDs for top, infra, peripheral, PLL, audio, USB, PCIe, Ethernet, SATA, and SGMII blocks.

**Important APIs/data structures:** Namespaces include `CLK_TOP_*`, `CLK_INFRA_*`, `CLK_PERI_*`, `CLK_APMIXED_*`, `CLK_AUDIO_*`, `CLK_SSUSB_*`, `CLK_PCIE_*`, `CLK_ETH_*`, `CLK_SATA_*`, `CLK_SGMII_*`, and `CLK_PERIBUS_*`, with range sentinels such as `CLK_*_NR_CLK`.

**Control flow:** The file is a macro catalog only. Drivers interpret the IDs as indexes into provider-specific clock tables.

**Dependencies:** It has no includes and uses `_DT_BINDINGS_CLK_MT7622_H`.

**Integration points:** It connects MT7622 networking-oriented SoC clocks for audio, USB, PCIe, Ethernet, SATA, SGMII, top muxes, PLLs, and peripheral gates to DTS consumers.

**Risks:** MT7622 has several high-speed I/O domains with similar names to MT7629 and MT7986; cross-SoC copy/paste can compile but select nonexistent IDs. Provider-local values overlap between blocks.

**Test/build signals:** Compile MT7622 DTBs and clock providers; ensure each provider table length matches its `*_NR_CLK`.
