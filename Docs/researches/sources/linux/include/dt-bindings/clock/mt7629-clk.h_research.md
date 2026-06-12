# Research: sources/linux/include/dt-bindings/clock/mt7629-clk.h

**Purpose:** Defines the MediaTek MT7629 clock binding IDs for DTS and clock controller drivers.

**Important APIs/data structures:** The header exports `CLK_TOP_*`, `CLK_INFRA_*`, `CLK_PERI_*`, `CLK_APMIXED_*`, `CLK_SSUSB_*`, `CLK_PCIE_*`, `CLK_ETH_*`, `CLK_SGMII_*`, and `CLK_PERIBUS_*` constants. Top clock and peripheral IDs are the largest groups.

**Control flow:** There is no logic. Constants are used as compile-time clock specifier cells and provider lookup indexes.

**Dependencies:** It has no nested includes and is guarded by `_DT_BINDINGS_CLK_MT7629_H`.

**Integration points:** It links MT7629 top clock generation, infrastructure/peripheral gates, PLLs, USB, PCIe, Ethernet, and SGMII clocks with device-tree consumers.

**Risks:** The file resembles MT7622 but has different totals and some different Ethernet/SGMII names. Reusing IDs across SoCs without checking this header can cause invalid clock references.

**Test/build signals:** MT7629 DTB builds and provider table checks against `CLK_*_NR_CLK` values provide validation.
