# Research: sources/linux/arch/sh/mm/ioremap_fixed.c

## Purpose
- Implements fixed-slot SH I/O remapping support for configurations that reserve a stable virtual window for selected device mappings.

## Important APIs/Data Structures
- Important routines are the fixed-map allocation and teardown helpers used when `CONFIG_IOREMAP_FIXED` is enabled.
- Locally defined functions include ioremap_fixed_init, ioremap_fixed, iounmap_fixed.

## Control Flow
- The file allocates from the fixed ioremap window, installs PTEs with the requested attributes, flushes cache/TLB state, and releases the slot on unmap.

## Dependencies
- Includes architecture and kernel interfaces: linux/vmalloc.h, linux/ioport.h, linux/module.h, linux/mm.h, linux/io.h, linux/memblock.h, linux/proc_fs.h, asm/fixmap.h, ....
- Depends on `ioremap.h`, cache/TLB helpers, and the fixed-mapping address-space layout configured for SH.

## Integration Points
- Activated by `CONFIG_IOREMAP_FIXED` and used as a specialized backend by the normal ioremap path.

## Risks
- Fixed-window exhaustion or stale TLB/cache state would produce confusing MMIO aliasing failures.

## Test/Build Signals
- File size is 135 lines, which is a rough signal of maintenance complexity and review surface.
- Build signal is `obj-$(CONFIG_IOREMAP_FIXED)` in `arch/sh/mm/Makefile`; runtime validation needs repeated map/unmap use of fixed slots.
