# Research: sources/linux/arch/hexagon/include/asm/io.h

## Purpose
This header defines the Hexagon-facing interface surface for `sources/linux/arch/hexagon/include/asm/io.h`. It packages inline helpers, constants, and type contracts that other architecture or generic kernel code includes to access the behavior represented by `_ASM_IO_H`, `__raw_readb`, `__raw_readw`, and `__raw_readl`.

## Important APIs/Data Structures
Primary callable surface: `remap_area_pages`, `virt_to_phys`, `__raw_readb`, `__raw_readw`, `__raw_readl`, `__raw_writeb`, `__raw_writew`, and `__raw_writel`. Important constants/macros: `_ASM_IO_H`, `__raw_readb`, `__raw_readw`, `__raw_readl`, `__raw_writeb`, `__raw_writew`, `__raw_writel`, `_PAGE_IOREMAP`, `virt_to_phys`, and `phys_to_virt`. Direct dependencies exposed in the file include `linux/types.h`, `asm/page.h`, `asm/cacheflush.h`, and `asm-generic/io.h`.

## Control Flow
There is little standalone runtime flow in the header itself. Instead, call sites in including translation units expand the inline helpers or macros here, so the effective flow is determined by how those units use the exported operations and constants.

## Dependencies
Header-level dependencies: `linux/types.h`, `asm/page.h`, `asm/cacheflush.h`, and `asm-generic/io.h`.

## Integration Points
This header is an integration seam: architecture `.c` files and generic kernel code include it to obtain Hexagon-specific implementations or constants. The real integration point is therefore every translation unit that depends on the declarations exported here.

## Risks
Inline assembly, macros, or type definitions in headers can create wide fan-out regressions because many translation units compile them independently. Constant or macro contract changes around `_ASM_IO_H`, `__raw_readb`, `__raw_readw`, and `__raw_readl` may silently break callers.

## Test/Build Signals
Build health is signaled first by successful architecture compilation with the relevant config options enabled.
