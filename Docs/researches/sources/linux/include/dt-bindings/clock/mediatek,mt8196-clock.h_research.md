# Research: sources/linux/include/dt-bindings/clock/mediatek,mt8196-clock.h

**Purpose:** Defines the MT8196 clock binding IDs for DTS and Linux clock-provider code. It is an ABI surface for a large collection of MT8196 clock domains.

**Important APIs/data structures:** The exported constants cover `CKSYS`, `APMIXEDSYS`, secondary `CKSYS_GP2` and `APMIXEDSYS_GP2`, I2C wrappers, peripheral and UFS/PCIe external PHY configuration, VLP clocks, display, overlay, media data path, video decode/encode, camera, GPU, and CPU PLL IDs. Key namespaces include `CLK_TOP_*`, `CLK_TOP2_*`, `CLK_MM*_*`, `CLK_OVL*_*`, `CLK_MDP*_*`, `CLK_VLP_*`, and `CLK_PERI_*`.

**Control flow:** The header has no executable paths. It provides compile-time constants selected by DTS authors and consumed by driver lookup arrays.

**Dependencies:** There are no `#include` dependencies; `_DT_BINDINGS_CLK_MT8196_H` prevents repeated inclusion.

**Integration points:** It is the central ID catalog for MT8196 common clocks, low-power clocks, external PHY clocks, media/display clocks, and CPU/GPU PLL providers.

**Risks:** Multiple domains use local ID zero, so the provider phandle is as important as the macro value. Large multimedia ranges make off-by-one table sizing and accidental reuse of an ID the main maintenance hazards.

**Test/build signals:** Compile DTBs that reference MT8196 clock IDs and ensure provider drivers define descriptor arrays matching each range and terminal count macro.
