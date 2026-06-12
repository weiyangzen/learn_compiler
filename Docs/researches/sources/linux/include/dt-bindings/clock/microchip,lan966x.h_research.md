# Research: sources/linux/include/dt-bindings/clock/microchip,lan966x.h

**Purpose:** Exposes clock IDs for the Microchip LAN966x clock controller to device tree.

**Important APIs/data structures:** The header defines generated clock IDs `GCK_ID_*` for QSPI, SDMMC, PI, MCAN, FLEXCOM, timer, and USB reference clocks, plus gate IDs `GCK_GATE_*` for UHPHS, UDPHS, MCRAMC, and HMATRIX. `N_CLOCKS` gives the total public count.

**Control flow:** There is no executable code. The macros are compile-time IDs consumed by the LAN966x clock provider and device-tree nodes.

**Dependencies:** The file has no includes and uses `_DT_BINDINGS_CLK_LAN966X_H`.

**Integration points:** It integrates serial, storage, CAN, USB, timer, memory, and bus-matrix clock consumers with LAN966x clock hardware.

**Risks:** `N_CLOCKS` must remain synchronized with the highest exported ID. Generated clocks and gate clocks share one numeric namespace, so inserting IDs in the middle can break existing DTBs.

**Test/build signals:** Compile LAN966x DTBs and clock driver code; table length checks should match `N_CLOCKS`.
