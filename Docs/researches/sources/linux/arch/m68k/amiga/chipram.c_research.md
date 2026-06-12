# Research: sources/linux/arch/m68k/amiga/chipram.c

## Purpose
Manages a resource-tracked allocator for Amiga chip RAM, which certain devices require for DMA-visible memory.

## Important APIs/Data Structures
Defines exported `amiga_chip_size`, `amiga_chip_init()`, `amiga_chip_alloc()`, `amiga_chip_alloc_res()`, `amiga_chip_free()`, and `amiga_chip_avail()`. Uses a root `struct resource` named `chipram_res` and atomic counter `chipavail`.

## Control Flow
Initialization registers the whole chip RAM range under `iomem_resource` and seeds the availability counter. Allocations round to page size, reserve subresources under `chipram_res`, decrement available bytes, and return a Zorro-II virtual mapping. Frees look up the resource by physical address, release it, and restore the counter.

## Dependencies
Depends on Amiga hardware presence detection, Zorro-II address translation macros, generic resource management, and slab allocation.

## Integration Points
Used immediately by `amisound.c` and potentially by other Amiga DMA-capable drivers. `config_amiga()` initializes the allocator after memory resources are registered.

## Risks
The comment explicitly warns that `amiga_chip_alloc_res()` is intended for very early users that may not safely free memory later. Incorrect physical/virtual translation or resource bookkeeping would corrupt scarce chip RAM accounting.

## Test/Build Signals
Built for every Amiga kernel. Validation is successful early chip RAM reservations and correct availability tracking under drivers that allocate/free chip RAM.
