# Research: sources/linux/arch/powerpc/platforms/chrp/pci.c

## Purpose
Provides CHRP PCI host-bridge discovery, config-space accessors, and platform-specific PCI quirks for several bridge families and board variants. It is the main PCI bring-up file for CHRP systems.

## Important APIs/Data Structures
Defines GG2 and RTAS-based `struct pci_ops`, exports `gg2_pci_config_base`, and implements `chrp_find_bridges()`. It also contains helper setup routines such as `hydra_init()`, `setup_python()`, `setup_peg2()`, plus `DECLARE_PCI_FIXUP_*` quirks for Winbond/VIA IDE behavior.

## Control Flow
At boot, `chrp_find_bridges()` scans the device tree root for PCI nodes, allocates a `pci_controller` per bridge, interprets `bus-range` and `ranges`, selects the correct config accessor model from the firmware model string, and applies board-specific setup such as Pegasos or LongTrail handling. During enumeration, PCI fixups adjust broken IDE and southbridge behavior after device discovery.

## Dependencies
Depends on OF address parsing, RTAS PCI config services, legacy indirect PCI support, Hydra/Grackle bridge knowledge, and generic PowerPC PCI bridge helpers. It also shares declarations with `chrp.h` and register constants from `gg2.h`.

## Integration Points
Hooked into the CHRP machine descriptor through `.discover_phbs = chrp_find_bridges`. Its controller objects feed the generic PCI core, while the fixups affect specific downstream devices that CHRP firmware or hardware leaves in unusable states.

## Risks
This file mixes multiple bridge models and board quirks, so wrong model detection can route all config cycles through the wrong mechanism. The code also assumes firmware properties like `model`, `bus-range`, and DMA ranges are present enough to build a coherent PCI topology.

## Test/Build Signals
Strong signals are successful PCI enumeration, correct MMIO/IO window setup, and absence of config-space access faults on boards like Pegasos or LongTrail. Build-time health shows up as successful linkage against RTAS, OF, and PCI bridge helpers and no unresolved `DECLARE_PCI_FIXUP_*` references.
