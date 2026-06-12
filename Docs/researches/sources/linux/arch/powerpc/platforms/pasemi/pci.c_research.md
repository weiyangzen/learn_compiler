# Research: sources/linux/arch/powerpc/platforms/pasemi/pci.c

## Purpose
Implements PA Semi PCI host-bridge access, config-space workarounds, and host-bridge discovery. It is the platform-specific PCI root complex driver for PWRficient systems.

## Important APIs/Data Structures
Key routines are `pa_pxp_read_config()`, `pa_pxp_write_config()`, `pas_add_bridge()`, `pas_pci_init()`, and `pasemi_pci_getcfgaddr()`. It defines the `pa_pxp_ops` accessor table, the `pasemi_pci_controller_ops` object, the bug-5945 workaround, and optional Nemo SB600 enumeration flag handling.

## Control Flow
Boot-time `pas_pci_init()` enables scanning of all PCIe devices, finds the `pasemi,rootbus` node, allocates a host bridge, maps a large config window, interprets OF ranges, and performs early ISA bridge discovery. Runtime config reads/writes validate offsets, optionally apply the 5945 workaround, toggle SB600 enumeration policy when needed, and access config space via the mapped PXP window.

## Dependencies
Depends on OF bridge discovery, generic PowerPC PCI bridge helpers, ISA bridge early discovery, and fixed PA Semi config-window semantics. The Nemo-specific path additionally depends on a compatible IOB node and special root-port behavior for the SB600 southbridge.

## Integration Points
Referenced from the PA Semi machine descriptor through `.discover_phbs = pas_pci_init`, and used by `setup.c`, `msi.c`, and other platform code via `pasemi_pci_getcfgaddr()` and `pasemi_pci_controller_ops`. It is the base of all PCI enumeration on PA Semi hardware.

## Risks
This file encodes several hardware-specific exceptions, so incorrect gating around the 5945 or SB600 workarounds can destabilize enumeration. The large fixed config-space mapping and special root-port assumptions also make the implementation brittle to future host-bridge variants.

## Test/Build Signals
Build signal is successful linkage with OF and PCI bridge support. Runtime signal is stable PCI enumeration, correct access to device config registers, and successful Nemo/SB600 discovery on affected systems without spurious root-port errors.
