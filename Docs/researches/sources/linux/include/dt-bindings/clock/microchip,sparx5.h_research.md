# Research: sources/linux/include/dt-bindings/clock/microchip,sparx5.h

**Purpose:** Defines the public clock IDs for the Microchip Sparx5 clock controller binding.

**Important APIs/data structures:** The header exposes `CLK_ID_CORE`, `CLK_ID_DDR`, `CLK_ID_CPU2`, `CLK_ID_ARM2`, `CLK_ID_AUX1` through `CLK_ID_AUX4`, `CLK_ID_SYNCE`, and `N_CLOCKS`.

**Control flow:** There is no executable code. The constants are clock specifier indexes for device tree and provider drivers.

**Dependencies:** The file has no includes and uses `_DT_BINDINGS_CLK_SPARX5_H`.

**Integration points:** It maps Sparx5 core, DDR, secondary CPU/ARM, auxiliary, and synchronous Ethernet clocks into the device-tree clock framework.

**Risks:** The namespace is small, so any renumbering is highly visible but still ABI-breaking. `N_CLOCKS` must stay one past the last valid ID.

**Test/build signals:** Sparx5 DTB builds and clock driver array sizing against `N_CLOCKS` are the relevant checks.
