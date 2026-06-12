# Research: sources/linux/lib/iomap.c

## Purpose
This file provides the generic default implementation of the `ioread*()`, `iowrite*()`, repeated I/O accessors, I/O port mapping, and PCI unmap helpers. It abstracts whether an `__iomem` cookie represents port I/O or memory-mapped I/O by encoding low port numbers in pointer values when the architecture uses the generic implementation.

## Important APIs and Data Structures
- `ioread8/16/16be/32/32be()` and, on 64-bit builds, `__ioread64_*()` read scalar values from PIO or MMIO.
- `iowrite8/16/16be/32/32be()` and 64-bit variants write scalar values after KMSAN source-memory checks.
- `ioread*_rep()` and `iowrite*_rep()` transfer repeated byte/word/dword streams.
- `ioport_map()` and `ioport_unmap()` encode and release PIO cookies when `CONFIG_HAS_IOPORT_MAP` is set.
- `pci_iounmap()` dispatches to `iounmap()` only for MMIO cookies.
- `PIO_OFFSET`, `PIO_MASK`, `PIO_RESERVED`, and `IO_COND()` implement the generic PIO-vs-MMIO cookie convention.

## Control Flow
Each public accessor casts the `__iomem` address to an integer and runs through `IO_COND()`. Addresses at or above `PIO_RESERVED` are treated as MMIO and call `readb/readw/readl`, `writeb/writew/writel`, `__raw_*` repeated helpers, or `iounmap()`. Encoded values between `PIO_OFFSET` and `PIO_RESERVED` are masked to a hardware port and use `inb/inw/inl`, `outb/outw/outl`, or string I/O helpers. Invalid low addresses are rate-limited through `bad_io_access()` and return all-ones read values.

## Dependencies
The file depends on `<linux/io.h>` for I/O primitives, `<linux/pci.h>` for PCI unmap integration, `<linux/kmsan-checks.h>` for sanitizer annotations, and `<linux/export.h>` for exported symbols. Endian conversion uses `swab*()` fallbacks unless architecture-specific PIO/MMIO big-endian helpers are defined.

## Integration Points
Device drivers and bus layers consume these exported symbols through the generic I/O API. Architecture code can replace parts of this file by defining helper macros such as `mmio_insb`, `__iowrite32_copy`, or implementing its own I/O accessor layer. PCI code calls `pci_iounmap()` to avoid needing to know whether a BAR mapping was PIO or MMIO.

## Risks
The pointer-encoded PIO scheme assumes MMIO mappings never live in the low reserved range; architectures that violate this must not use this implementation. Repeated MMIO accessors deliberately use raw accesses without byte-order conversion or barriers, so callers must apply ordering separately. Incorrect cookies only warn a limited number of times and otherwise return sentinel values, which can obscure repeated misuse.

## Test/Build Signals
Build coverage depends on `CONFIG_64BIT`, `CONFIG_HAS_IOPORT_MAP`, and `CONFIG_PCI`. KMSAN behavior is signaled by `__no_kmsan_checks`, `kmsan_check_memory()`, and `kmsan_unpoison_memory()` annotations. Runtime validation is mostly through WARNs on invalid low-address I/O cookies and through driver exercising of exported I/O accessors.
