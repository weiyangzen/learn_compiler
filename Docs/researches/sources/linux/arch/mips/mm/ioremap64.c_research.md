# Research: sources/linux/arch/mips/mm/ioremap64.c

## Purpose
This file implements the 64-bit MIPS `ioremap_prot()` shortcut that maps device physical addresses through direct virtual segments instead of building VM-area page tables.

## Important APIs/Data Structures
The important APIs are `ioremap_prot()` and `iounmap()`. The key policy choice is whether the requested cache mode chooses `IO_BASE` or `UNCAC_BASE` when platform code does not override the mapping.

## Control Flow
The mapper first defers to `plat_ioremap()`. If the platform does not provide a custom mapping, it simply adds the physical offset to either the cached or uncached direct-map base and returns that virtual address. Unmap likewise delegates only to `plat_iounmap()` because direct-segment mappings need no vmalloc teardown.

## Dependencies
It depends on the platform `plat_ioremap()`/`plat_iounmap()` hooks and on the architecture's direct-map base constants. Visible compile-time dependencies include `<linux/io.h>`, `<ioremap.h>`.

## Integration Points
This file is the `CONFIG_64BIT` counterpart to `ioremap.c` and integrates platform override hooks with MIPS direct-map conventions.

## Risks
The simplicity is also the main risk: this path assumes the physical range is suitable for direct-segment access and that cacheability can be expressed purely by choosing the base segment. Any platform that needs more complex attributes must intercept through `plat_ioremap()`.

## Test/Build Signals
Build signals are successful selection under `CONFIG_64BIT` and clean export of the architecture ioremap symbols. Runtime signals are correct cached vs uncached direct mappings on 64-bit MIPS platforms.
