# Research: sources/linux/arch/sparc/mm/io-unit.c

## Purpose
Implements DMA mapping support for the SUN4D IO-UNIT. It initializes IO-UNIT page tables, allocates DVMA slots from a bitmap/rotor allocator, maps physical or scatter-gather memory into IO-UNIT space, and exposes a `dma_map_ops` backend.

## Important APIs/Data Structures
- Initialization: `iounit_iommu_init`, `iounit_init`.
- Mapping helpers: `iounit_get_area`, `iounit_map_phys`, `iounit_map_sg`, `iounit_unmap_phys`, `iounit_unmap_sg`.
- Optional SBUS allocation helpers: `iounit_alloc`, `iounit_free`.
- Static backend table: `iounit_dma_ops`.
- Uses `struct iounit_struct`, IO-UNIT page table entries, bitmap state, and per-device `archdata.iommu`.

## Control Flow
- Boot-time init walks OF nodes named `"sbi"`, allocates and maps the IO-UNIT structures, clears the external page table, and installs DMA ops on the device.
- `iounit_get_area` chooses one of several DVMA bitmap regions based on transfer size, scans for a contiguous free span, writes IOPTEs into the page table, and returns the DVMA address.
- Map/unmap calls wrap the allocator and clear bitmap bits on release.
- SBUS allocation obtains normal pages, reserves DVMA space, installs both CPU PTEs and IO-UNIT PTEs, and flushes cache/TLB state.

## Dependencies
- Includes kernel init/slab/spinlock/MM/DMA/OF headers plus SPARC IO, IO-UNIT, cacheflush, TLB, and DMA headers.
- Depends on `sparc_dma_alloc_resource`, `of_ioremap`, `of_propagate_archdata`, and SRMMU page-table helpers.

## Integration Points
- Registers via `subsys_initcall(iounit_init)`.
- Supplies `dma_map_ops` for SUN4D platform devices discovered through Open Firmware.
- Uses `mm_32.h` only for local architecture MM linkage.

## Risks
- The bitmap/rotor allocator is custom and panic-based on exhaustion, which is acceptable for early platform code but unforgiving.
- `iounit_free` is effectively unimplemented in this file, signaling an incomplete or platform-limited coherent-allocation lifecycle.

## Test/Build Signals
- Built only for SPARC32.
- Meaningful runtime signals are successful OF discovery, working DMA mappings for SBUS devices, and correct bitmap reclamation under repeated map/unmap activity.
