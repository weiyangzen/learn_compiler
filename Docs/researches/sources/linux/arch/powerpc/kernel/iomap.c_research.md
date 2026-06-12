# Research: sources/linux/arch/powerpc/kernel/iomap.c

## Purpose
This file implements the minimal PowerPC `iomap` adapter for mapping legacy I/O ports and safely unmapping PCI I/O mappings while recognizing PowerPC-specific pseudo-port address spaces.

## Important APIs/data structures
- Exported functions: `ioport_map`, `pci_iounmap`.
- Address-space helpers used: `_IO_BASE`, `isa_vaddr_is_ioport`, `pcibios_vaddr_is_ioport`, `iounmap`.

## Control flow
- `ioport_map` simply returns the requested port offset added to `_IO_BASE`, reflecting the PowerPC virtual encoding for port I/O space.
- `pci_iounmap` no-ops if the supplied address is one of the PowerPC special virtual encodings for ISA or PCI I/O ports; otherwise it delegates to `iounmap`.

## Dependencies
- Generic PCI and MM headers plus `asm/io.h`, `asm/pci-bridge.h`, and `asm/isa-bridge.h`.

## Integration points
- Called by generic PCI/iomap consumers that expect `ioport_map` and `pci_iounmap` hooks.
- Encodes the convention established by the platform I/O bridge code for what constitutes a pseudo-port mapping.

## Risks
- The implementation is intentionally tiny, so correctness depends on the address classification helpers elsewhere.
- If `_IO_BASE` conventions change, this file would silently return wrong virtual addresses.

## Test/build signals
- `pci_iounmap` is only built under `CONFIG_PCI`.
- Validation comes from generic I/O-port users and PCI teardown paths on PowerPC systems.
- No direct tests are included.
