# Research: sources/linux/arch/powerpc/platforms/chrp/gg2.h

## Purpose
Defines Gallileo GG2 bridge address constants and register offsets used by CHRP PCI code. It centralizes the fixed-memory map for a specific host bridge implementation.

## Important APIs/Data Structures
The file provides MMIO base addresses such as `GG2_PCI_MEM_BASE`, `GG2_PCI_CONFIG_BASE`, and `GG2_INT_ACK_SPECIAL`, plus register offsets like `GG2_PCI_BUSNO`, `GG2_PCI_PPC_CTRL`, and DRAM control/status registers. It also declares the shared mapping pointer `gg2_pci_config_base`.

## Control Flow
There is no runtime control flow here; runtime consumers use these constants to compute MMIO addresses and configure PCI accessors. The header therefore shapes control flow indirectly by determining how `pci.c` performs read/write transactions and bridge setup.

## Dependencies
Depends only on the C preprocessor and inclusion by CHRP platform code. Its semantic dependency is on hardware documentation matching the encoded addresses and offsets.

## Integration Points
Used by `sources/linux/arch/powerpc/platforms/chrp/pci.c` and related bridge setup code. The exported `gg2_pci_config_base` declaration ties the constants to an actual virtual mapping at runtime.

## Risks
Any wrong constant here produces widespread, hard-to-debug MMIO failures because all GG2 accessors trust the values. The file also embeds a legacy fixed map, so it is sensitive to assumptions about non-device-tree-discovered hardware layout.

## Test/Build Signals
Compile signal is simple header inclusion. Runtime signal comes from successful PCI config-space access, interrupt acknowledge behavior, and correct host-bridge initialization on GG2-backed CHRP systems.
