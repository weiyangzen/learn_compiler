# Research: sources/linux/include/asm-generic/iomap.h

## Purpose
Declares the generic iomap cookie type and port/MMIO accessors used by PCI and driver I/O mapping code.

## Important APIs/Data Structures
- Inline functions: `ioremap_np`.
- Macros and aliases: `ioremap_wc`, `ioremap_wt`, `ioremap_np`.
- Data declarations: 26 extern declaration(s).

## Control Flow
Callers enter through the inline helpers (`ioremap_np()`); those helpers usually reduce to arithmetic on arguments, architecture hook calls, or fallback macros at compile time. Configuration branches visible here include `CONFIG_HAS_IOPORT_MAP`. Architecture-provided symbols can short-circuit defaults through guards such as `ioremap_np`, `ioremap_wc`, `ioremap_wt`.

## Dependencies
- Includes: `<linux/linkage.h>`, `<asm/byteorder.h>`, `<asm-generic/pci_iomap.h>`.
- Configuration symbols: `CONFIG_HAS_IOPORT_MAP`.

## Integration Points
It integrates with driver I/O paths where address-space ordering, endian handling, and resource lifetime must match the architecture contract. Integration is mainly through external definitions supplied by architecture or core kernel object files, macro aliases consumed by generic kernel headers, inline APIs compiled into call sites. Consumers depend on the exact symbol names and on whether architecture headers define overrides before this file is included.

## Risks
- I/O accessor changes can break device drivers through wrong ordering, address-space translation, endian conversion, or resource lifetime assumptions.

## Test/Build Signals
- Primary validation is compile coverage under architectures that include this asm-generic header, with both default fallback and architecture-override configurations where applicable.
- Build matrices should toggle visible configuration branches such as `CONFIG_HAS_IOPORT_MAP`.
- Driver probe tests, sparse address-space checking, and boot tests on platforms using generic I/O accessors are the practical signals.
