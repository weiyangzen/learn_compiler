# Research: sources/linux/arch/powerpc/platforms/82xx/Kconfig

## Purpose
This Kconfig file defines support for 82xx/PQ2-based boards in this directory and selects the common SoC infrastructure they require.

## Important APIs/Data Structures
Key config symbols are `PPC_82xx`, `EP8248E`, and `MGCOGE`. The file also selects shared dependencies like `FSL_SOC`, `CPM2`, `PPC_INDIRECT_PCI`, `PHYLIB`, and `MDIO_BITBANG`.

## Control Flow
There is no runtime flow. The file controls which board files and common PQ2 code are compiled, and whether networking/PCI support dependencies are brought in.

## Dependencies
Top-level dependency is `PPC_BOOK3S_32`. Individual boards depend on the enclosing `PPC_82xx` menu.

## Integration Points
Feeds the 82xx `Makefile` and determines whether `pq2.o`, `ep8248e.o`, and `km82xx.o` are linked.

## Risks
The selected helper stacks differ by board. For example, EP8248E expects MDIO bit-bang support if Ethernet is enabled, while MGCOGE depends on CPM2 and indirect PCI infrastructure.

## Test/Build Signals
Build output and the presence of corresponding machine descriptors are the main signals. There are no runtime behaviors in the Kconfig file itself.
