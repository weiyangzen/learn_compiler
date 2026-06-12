# Research: sources/linux/include/dt-bindings/clock/mpc512x-clock.h

**Purpose:** Exposes clock IDs for Freescale/NXP MPC512x clock bindings.

**Important APIs/data structures:** The file defines a single `MPC512x_CLK_*` namespace, starting with dummy/reference/system clocks and covering DIU, VIU, CSB, E300, IPS, PCI, NAND, SATA, PSC, FEC, USB, SDHC, MBX, SPDIF, CAN, clock outputs, and `MPC512x_CLK_LAST_PUBLIC`.

**Control flow:** No executable control flow exists. The macros are compile-time integer IDs for clock providers and DTS references.

**Dependencies:** It has no includes and uses `_DT_BINDINGS_CLOCK_MPC512x_CLOCK_H`.

**Integration points:** It connects MPC512x CPU, bus, media, communication, storage, networking, USB, CAN, and external clock output consumers to the platform clock controller.

**Risks:** `MPC512x_CLK_LAST_PUBLIC` aliases the last usable ID rather than being one-past-the-end, so count calculations must account for that convention. The lowercase `x` in macro names and guard is unusual but intentional.

**Test/build signals:** Build MPC512x platform code and DTBs, and verify driver code treats `LAST_PUBLIC` as an inclusive limit.
