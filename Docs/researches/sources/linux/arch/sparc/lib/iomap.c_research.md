# Research: sources/linux/arch/sparc/lib/iomap.c

## Purpose
Minimal SPARC implementation of the generic `iomap` interfaces, treating an I/O port number as its own mapping cookie.

## Important APIs/Data Structures
- Exported APIs: `ioport_map`, `ioport_unmap`, and, under `CONFIG_PCI`, `pci_iounmap`.
- There are no extra data structures; the returned `__iomem` pointer is just the casted port number.

## Control Flow
There is effectively no runtime algorithm: `ioport_map()` casts the incoming port to `void __iomem *`, and the unmap helpers intentionally do nothing.

## Dependencies
Dependencies are `linux/pci.h`, `linux/module.h`, `asm/io.h`. Build-visible context: `obj-$(CONFIG_SPARC64) += iomap.o`

## Integration Points
This file satisfies the generic Linux iomap API for SPARC platforms that do not need an extra translation layer for I/O port cookies.

## Risks
The simplicity is the design: if a future SPARC platform ever needs a real I/O-port mapping translation, this file would become the choke point.

## Test/Build Signals
The source is 28 lines long and exposes 3 locally visible symbol(s). Observable implementation traits in the file are mostly straight-line integer/memory operations. Successful assembly or compilation also depends on the include/macro contract staying consistent with neighboring SPARC library files.
