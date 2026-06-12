# Research: sources/linux/arch/x86/pci/legacy.c

## Purpose
`legacy.c` implements old-style PCI bus discovery for x86 systems that still rely on legacy configuration mechanisms and peer-host-bridge scanning.

## Important APIs/data structures
- `pci_legacy_init()`: probes root bus 0 with legacy raw ops.
- `pcibios_scan_specific_bus()`: exported helper that scans a specific bus number for peer bridges.
- `pci_subsys_init()`: `subsys_initcall()` wrapper that invokes platform PCI init, legacy fallback, IRQ init, and final `pcibios_init()`.

## Control flow
If `x86_init.pci.init()` says generic legacy init is needed, the file checks `raw_pci_ops`, probes bus 0, then scans additional buses up to `pcibios_last_bus`. `pcibios_scan_specific_bus()` walks devfns, using stride 1 under Jailhouse paravirtualization and stride 8 otherwise, and promotes any discovered peer bus into a root scan.

## Dependencies
It relies on `raw_pci_read()`, `pcibios_scan_root()`, `pci_find_bus()`, and `x86_init` hooks from the x86 PCI layer. Jailhouse affects probing stride via `<asm/jailhouse_para.h>`.

## Integration points
This file bridges platform-specific early setup into the generic PCI core initialization sequence. It also exports `pcibios_scan_specific_bus()` for other x86 PCI fixups that need explicit peer-bus discovery.

## Risks
Legacy probing can miss devices if `pcibios_last_bus` is stale or if raw config access is unavailable. Peer-bus discovery is heuristic and depends on firmware-provided limits and readable vendor IDs.

## Test/build signals
Build-time signal is `subsys_initcall(pci_subsys_init)`. Runtime logs include `PCI: Probing PCI hardware`, `PCI: Discovered peer bus`, and `PCI: System does not support PCI`.
