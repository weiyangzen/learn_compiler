# Research: sources/linux/arch/sparc/kernel/ioport.c

## Purpose
Implements SPARC32 I/O virtual mapping allocation and DVMA resource bookkeeping. It backs `ioremap()/iounmap()`, OpenFirmware-flavored mapping helpers, simple early static resource allocation, and procfs views of the active I/O/DVMA maps.

## Important APIs/Data Structures
- Global resources `_sparc_dvma` and `sparc_iomap` define the virtual address regions for DVMA and I/O mappings.
- `struct xresource` is a small static resource wrapper used before dynamic allocation is safe or convenient.
- Exported APIs include `ioremap()`, `iounmap()`, `of_ioremap()`, `of_iounmap()`, `sparc_dma_alloc_resource()`, `sparc_dma_free_resource()`, and `sbus_set_sbus64()`.

## Control Flow
- `ioremap()` formats a resource name and delegates to `_sparc_alloc_io()`.
- `_sparc_alloc_io()` allocates a `resource` from the static pool or heap, then `_sparc_ioremap()` reserves virtual space under `sparc_iomap` and calls `srmmu_mapiorange()` to establish the mapping.
- `iounmap()` resolves the resource by virtual base, unmaps it through `_sparc_free_io()`, and frees either the static slot or heap allocation.
- DVMA helpers allocate/free resource-space only; they do not program DMA hardware directly.
- Optional procfs registration exposes `io_map` and `dvma_map`.

## Dependencies
- Uses generic resource-tree APIs, MM helpers, OF helpers, SPARC MMU mapping primitives, and LEON cache-coherency helpers.

## Integration Points
- Architecture implementation of portable `ioremap()` APIs for SPARC32.
- Shared by platform and driver code needing reserved DVMA virtual address ranges.

## Risks
- Early static allocator capacity is tiny (`XNRES`), after which the file falls back to heap allocation with a one-time warning.
- Unmap/free validation is strict about alignment and region size; mismatched callers leave leaked or unreleased regions.
- Resource lookup is linear and noted as slow in comments.

## Test/Build Signals
- Build signals include exported `ioremap`/`iounmap` symbols and optional procfs entries.
- Runtime signals are successful MMIO access, visible `io_map`/`dvma_map` proc listings, and absence of `cannot free/cannot occupy` printk failures.
