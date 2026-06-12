# Research: sources/linux/include/dt-bindings/clock/mstar-msc313-mpll.h

**Purpose:** Defines MStar MSC313 MPLL divider clock IDs for device tree.

**Important APIs/data structures:** The public namespace is `MSTAR_MSC313_MPLL_DIV*`, with IDs for divide-by-2, 3, 4, 5, 6, 7, and 10 outputs.

**Control flow:** There is no logic. The constants are preprocessor IDs used in clock specifiers.

**Dependencies:** The header has no includes and is guarded by `_DT_BINDINGS_CLOCK_MSTAR_MSC313_MPLL_H`.

**Integration points:** It maps MPLL divider outputs to MStar MSC313 device-tree clock consumers and the MPLL clock provider.

**Risks:** IDs start at `1`, not `0`, so consumers and arrays must preserve the missing zero slot if the provider indexes directly. Adding new divisors must avoid changing existing numeric assignments.

**Test/build signals:** MSC313 DTB compilation and provider table checks for the non-zero base are the useful signals.
