# Research: sources/linux/arch/arm/mm/iomap.c

## Purpose
- Provides the minimal ARM I/O port and PCI I/O unmap glue needed so generic drivers can treat ARM I/O spaces through the standard Linux helpers.

## Important APIs/Data Structures
- Global exports `vga_base`, `pcibios_min_io`, and `pcibios_min_mem`.
- Optional `ioport_map`/`ioport_unmap` when `__io` is defined.
- `pci_iounmap` for freeing vmalloc-backed PCI mappings.

## Control Flow
- `ioport_map` simply converts a port number through the architecture `__io` mapping macro and `ioport_unmap` is a no-op for these mappings.
- `pci_iounmap` only calls `iounmap` if the address lies in the vmalloc/ioremap range, leaving static or direct mappings alone.

## Dependencies
- Uses generic PCI, ioport, and I/O headers plus `asm/vga.h`.
- Relies on the architecture `iounmap` implementation provided by `ioremap.c`.

## Integration Points
- Supports generic driver APIs that expect `ioport_map`/`pci_iounmap` to exist even on ARM platforms without x86-style port space.
- Bridges PCI resource users back to the ARM virtual mapping layer.

## Risks
- The logic is simple, but address-range checks in `pci_iounmap` must stay consistent with the ARM vmalloc/ioremap layout to avoid freeing static mappings.
- Changes here affect broad driver portability on ARM rather than one subsystem.

## Test/Build Signals
- Build gating depends on `__io` and `CONFIG_PCI`.
- Runtime issues show up as leaked PCI mappings or improper unmapping of vmalloc-backed I/O memory.
