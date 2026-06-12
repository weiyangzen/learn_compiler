# Research: sources/linux/arch/sparc/include/asm/pbm.h

## Purpose
Defines the SPARC PCI bus-module compatibility structures that bridge PROM-discovered PCI bus information into Linux PCI device state.

## Important APIs/Data Structures
- `struct linux_pbm_info` stores PROM node, PROM name, first PCI bus number, and the associated `pci_bus`.
- `struct pcidev_cookie` stores a `linux_pbm_info *` and PROM `device_node *` for non-bridge PCI devices.

## Control Flow
PCI bus discovery populates `linux_pbm_info`, then device enumeration attaches `pcidev_cookie` instances to `pci_dev.sysdata` so PROM-aware drivers can recover firmware context for each device.

## Dependencies
- Includes Linux PCI core plus `oplib.h` and PROM definitions.

## Integration Points
SPARC PCI host-bridge setup and PROM-aware PCI drivers use these structures to tie Linux devices back to firmware nodes.

## Risks
This compatibility layer is thin but important: stale PROM-node associations would break firmware-property lookups or board-specific PCI quirks.

## Test/Build Signals
Build signal is successful SPARC PCI subsystem compilation. Runtime signals are correct PROM-backed PCI device discovery and driver access to firmware metadata.
