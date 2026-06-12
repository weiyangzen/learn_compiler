# Research: sources/linux/include/dt-bindings/clock/mediatek,mt7988-clk.h

**Purpose:** Defines the public device-tree clock IDs for the MediaTek MT7988 clock controller blocks. It is a numeric binding contract used by DTS clock specifiers and matching clock drivers.

**Important APIs/data structures:** The file exports `#define` constants only. Major namespaces include `CLK_APMIXED_*`, `CLK_TOP_*`, `CLK_MCU_*`, `CLK_INFRA_*`, `CLK_ETHDMA_*`, `CLK_SGM0_*`, `CLK_SGM1_*`, `CLK_ETHWARP_*`, and `CLK_XFIPLL_*`, with `*_NR_CLK` sentinels ending several provider-local ID ranges.

**Control flow:** There is no executable control flow. Compile-time consumers include the header and use the integer IDs inside `clocks = <&provider ID>` style bindings.

**Dependencies:** The header has no `#include` dependencies and is protected by `_DT_BINDINGS_CLK_MT7988_H`.

**Integration points:** It integrates the MT7988 AP mixed PLLs, top clock generator, MCU muxes, infra clocks, Ethernet DMA, SGMII, Ethernet WARP, and XFI PLL providers with Linux device trees and clock-provider drivers.

**Risks:** Renumbering any existing macro breaks ABI for compiled device trees. Similar names across `ETHDMA`, `SGMII`, and `ETHWARP` make copy/paste mistakes likely, and each provider-local zero-based range must match the corresponding driver table.

**Test/build signals:** Useful checks are dt-binding compilation, kernel builds that include the header, and driver table size checks against each `*_NR_CLK` sentinel.
