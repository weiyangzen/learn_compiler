# Research: sources/linux/include/asm-generic/pci.h

## Purpose
Defines generic PCI BIOS/resource defaults and domain helpers.

## Important APIs/Data Structures
- Inline functions: `pcibios_assign_all_busses`.
- Macros and aliases: `PCIBIOS_MIN_IO`, `PCIBIOS_MIN_MEM`, `pcibios_assign_all_busses()`, `ARCH_GENERIC_PCI_MMAP_RESOURCE`.

## Control Flow
Callers enter through the inline helpers (`pcibios_assign_all_busses()`); those helpers usually reduce to arithmetic on arguments, architecture hook calls, or fallback macros at compile time. Configuration branches visible here include `CONFIG_PCI_DOMAINS`. Architecture-provided symbols can short-circuit defaults through guards such as `PCIBIOS_MIN_IO`, `PCIBIOS_MIN_MEM`, `pcibios_assign_all_busses`.

## Dependencies
- Includes: None visible in this header.
- Configuration symbols: `CONFIG_PCI_DOMAINS`.

## Integration Points
It is an asm-generic fallback header consumed by architecture headers that either include it directly or override selected symbols before inclusion. Integration is mainly through macro aliases consumed by generic kernel headers, inline APIs compiled into call sites. Consumers depend on the exact symbol names and on whether architecture headers define overrides before this file is included.

## Risks
- I/O accessor changes can break device drivers through wrong ordering, address-space translation, endian conversion, or resource lifetime assumptions.

## Test/Build Signals
- Primary validation is compile coverage under architectures that include this asm-generic header, with both default fallback and architecture-override configurations where applicable.
- Build matrices should toggle visible configuration branches such as `CONFIG_PCI_DOMAINS`.
- Driver probe tests, sparse address-space checking, and boot tests on platforms using generic I/O accessors are the practical signals.
