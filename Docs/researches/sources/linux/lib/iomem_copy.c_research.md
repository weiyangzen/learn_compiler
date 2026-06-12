# Research: sources/linux/lib/iomem_copy.c

## Purpose
This file provides generic fallback implementations of `memset_io()`, `memcpy_fromio()`, and `memcpy_toio()` for byte-oriented I/O-memory memory operations. It optimizes transfers by aligning to native word size and then using raw word accesses.

## Important APIs and Data Structures
- `memset_io()` fills an I/O memory range with a repeated byte value.
- `memcpy_fromio()` reads from I/O memory into normal RAM.
- `memcpy_toio()` writes from normal RAM into I/O memory.
- The code uses `volatile void __iomem *` for I/O memory, `IS_ALIGNED()`, and `get_unaligned()/put_unaligned()` for RAM-side unaligned word handling.

## Control Flow
Each helper first handles leading unaligned bytes until the I/O address reaches native word alignment. It then loops over `sizeof(long)` chunks using `__raw_readq/__raw_writeq` on 64-bit builds or `__raw_readl/__raw_writel` otherwise. A final byte loop handles the trailing remainder. `memset_io()` expands the byte fill value across a `long` before the aligned loop.

## Dependencies
The file depends on `<linux/align.h>`, `<linux/io.h>`, `<linux/types.h>`, `<linux/unaligned.h>`, and `<linux/export.h>`. `CONFIG_64BIT` selects 64-bit raw I/O operations.

## Integration Points
Drivers and generic kernel code use these functions for larger MMIO buffer operations. The implementations are protected by `#ifndef memset_io`, `#ifndef memcpy_fromio`, and `#ifndef memcpy_toio`, so architecture-specific implementations can replace them.

## Risks
Raw I/O operations do not provide higher-level ordering or endian conversion. Pointer arithmetic on `void __iomem *` follows kernel conventions and assumes compiler support. Incorrect assumptions about device tolerance for word-sized accesses could break hardware that requires byte-granular ordering.

## Test/Build Signals
The main build signals are fallback macro guards and `CONFIG_64BIT`. There are no local tests; validation comes from architecture builds and device-driver users that exercise the exported symbols.
