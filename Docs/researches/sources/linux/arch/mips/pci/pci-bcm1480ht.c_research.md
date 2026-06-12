# Research: sources/linux/arch/mips/pci/pci-bcm1480ht.c

## Purpose
Implements HyperTransport host support on BCM1480/1455 systems using the PCI abstraction, with config-space access, I/O and memory resource setup, and HT EOI mapping.

## Important APIs/Data Structures
Exports `bcm1480ht_pci_ops`, `bcm1480ht_controller`, and `bcm1480ht_pcibios_init`. Important state includes `ht_cfg_space`, `ht_eoi_space`, and `bcm1480ht_bus_status`.

## Control Flow
Init remaps the HT config window, marks the bus enabled unconditionally because firmware may not initialize all paths, maps the HT special/EOI window and I/O space, fills the controller fields, and registers it. Read/write callbacks are almost identical to the BCM1480 PCI path: they validate alignment, consult `bcm1480ht_can_access`, and access the remapped config window directly.

## Dependencies
Depends on BCM1480 HT physical address constants and generic MIPS PCI controller support.

## Integration Points
This file complements `pci-bcm1480.c` by registering a second hose with `.index = 1` and a custom `get_busno` callback. HT interrupt handling elsewhere depends on the exported `ht_eoi_space`.

## Risks
The code assumes scanning the HT bus is always safe even if firmware setup is partial. Access restrictions are minimal compared with complex HT topologies, so broader topology changes could require more filtering.

## Test/Build Signals
Signals include successful second-controller registration, functioning config access on HT devices, and correct use of the special EOI-mapped region by HT interrupt paths.
