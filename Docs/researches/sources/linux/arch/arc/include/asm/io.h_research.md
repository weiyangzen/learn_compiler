# Research: sources/linux/arch/arc/include/asm/io.h

## Purpose
Declares the ARC architecture interface built around `ioport_unmap`, `__raw_readb`, `__iormb`, and `__iowmb`.

## Important APIs/Data Structures
- Inline or declared helpers such as `ioport_unmap`, `__raw_readb`, `__raw_readw`, `__raw_readl`, and `__raw_writeb`: entry points consumed by ARC low-level code.
- Macros/constants such as `__iormb`, `__iowmb`, `ioremap`, `ioremap_prot`, `iounmap`, and `ioread16be`: compile-time contract exported by this header.
- Included headers `linux/types.h`, `asm/byteorder.h`, `asm/page.h`, and `linux/unaligned.h`: upstream contracts this header extends or wraps.

## Control Flow
This header is controlled primarily at compile time. Preprocessor conditionals such as `CONFIG_ISA_ARCV2` select which macros, structures, or helper declarations become visible to the including translation unit.

## Dependencies
- Header dependencies: `linux/types.h`, `asm/byteorder.h`, `asm/page.h`, `linux/unaligned.h`, `asm/barrier.h`, and `asm-generic/io.h`.
- Configuration coupling: `CONFIG_ISA_ARCV2`.

## Integration Points
This header integrates by defining the compile-time contract used by includers through `ioport_unmap`, `__raw_readb`, `__raw_readw`, `__iormb`, `__iowmb`, and `ioremap`.

## Risks
- Header mistakes propagate widely because macros, inline helpers, or structure layouts are compiled into many translation units at once.
- Heavy compile-time branching increases the risk of rarely built configuration combinations drifting out of sync.

## Test/Build Signals
- Compile-time variability is visible through `CONFIG_ISA_ARCV2`.
- No dedicated self-test lives in this file; practical validation comes from architecture builds, boot coverage, and the subsystem paths that exercise the exported interfaces.
