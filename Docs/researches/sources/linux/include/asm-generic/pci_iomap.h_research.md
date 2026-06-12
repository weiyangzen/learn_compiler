# Research: sources/linux/include/asm-generic/pci_iomap.h

## Purpose
Provides generic PCI iomap helpers for mapping BAR resources and table-based mappings.

## Important APIs/Data Structures
- Inline functions: `__pci_ioport_map`, `pci_iounmap`.
- Macros and aliases: `__pci_ioport_map(dev, port, nr)`, `__pci_ioport_map(dev, port, nr)`.
- Data declarations: struct `pci_dev`, 6 extern declaration(s).

## Control Flow
Callers enter through the inline helpers (`__pci_ioport_map()`, `pci_iounmap()`); those helpers usually reduce to arithmetic on arguments, architecture hook calls, or fallback macros at compile time. Configuration branches visible here include `CONFIG_GENERIC_PCI_IOMAP`, `CONFIG_HAS_IOPORT_MAP`, `CONFIG_NO_GENERIC_PCI_IOPORT_MAP`, `CONFIG_PCI`.

## Dependencies
- Includes: None visible in this header.
- Configuration symbols: `CONFIG_GENERIC_PCI_IOMAP`, `CONFIG_HAS_IOPORT_MAP`, `CONFIG_NO_GENERIC_PCI_IOPORT_MAP`, `CONFIG_PCI`.

## Integration Points
It integrates with driver I/O paths where address-space ordering, endian handling, and resource lifetime must match the architecture contract. Integration is mainly through external definitions supplied by architecture or core kernel object files, macro aliases consumed by generic kernel headers, inline APIs compiled into call sites. Consumers depend on the exact symbol names and on whether architecture headers define overrides before this file is included.

## Risks
- I/O accessor changes can break device drivers through wrong ordering, address-space translation, endian conversion, or resource lifetime assumptions.

## Test/Build Signals
- Primary validation is compile coverage under architectures that include this asm-generic header, with both default fallback and architecture-override configurations where applicable.
- Build matrices should toggle visible configuration branches such as `CONFIG_GENERIC_PCI_IOMAP`, `CONFIG_HAS_IOPORT_MAP`, `CONFIG_NO_GENERIC_PCI_IOPORT_MAP`, `CONFIG_PCI`.
- Driver probe tests, sparse address-space checking, and boot tests on platforms using generic I/O accessors are the practical signals.
