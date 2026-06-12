# Research: sources/linux/arch/arm64/kernel/pci.c

## Purpose
Implements the architecture wrappers for raw PCI config-space access and, under NUMA, PCI-bus to NUMA-node mapping.

## Important APIs/Data Structures
Exports `raw_pci_read()`, `raw_pci_write()`, and `pcibus_to_node()` when NUMA is enabled.

## Control Flow
Each raw access locates the target `struct pci_bus` by domain and bus number and then forwards the operation to that bus’s host-controller ops. If the bus is absent it returns `PCIBIOS_DEVICE_NOT_FOUND`.

## Dependencies
Depends only on the generic PCI core and, for NUMA, device-node helpers.

## Integration Points
Acts as the minimal arm64 arch glue expected by generic PCI config accessors and platform code that wants a standard raw access hook.

## Risks
The file itself is straightforward; correctness depends on host bridge registration and bus lookup. Returning device-not-found for missing buses is the only local policy.

## Test/Build Signals
No runtime logging. The only build signal is the `CONFIG_NUMA` gated symbol export.
