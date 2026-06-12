# Research: sources/linux/arch/mips/lib/iomap-pci.c

## Purpose
- Provides default PCI I/O port mapping helpers for legacy MIPS PCI drivers.

## Important APIs/Data Structures
- `__pci_ioport_map()` builds an MMIO cookie for a PCI I/O port range.
- `pci_iounmap()` conditionally calls `iounmap()` only when the address lies outside the controller's static I/O window.

## Control Flow
- `__pci_ioport_map()` fetches the root controller's `io_map_base`; if unset, it falls back to `mips_io_port_base`, warns loudly, and panics on multi-domain kernels to avoid corruption.
- `pci_iounmap()` leaves statically mapped controller windows alone but releases dynamically mapped ranges.

## Dependencies
- Only built under `CONFIG_PCI_DRIVERS_LEGACY` and depends on PCI core structures plus MIPS I/O helpers.

## Integration Points
- Bridges generic PCI legacy driver expectations onto MIPS controller-specific I/O windows.

## Risks
- Using the fallback `mips_io_port_base` on a controller that should have set `io_map_base` is dangerous enough that multi-domain kernels refuse to continue.

## Test/Build Signals
- Key signals are absence of the warning/panic path and correct operation of legacy PCI I/O accesses.
