# Research: sources/linux/arch/sparc/include/asm/iommu_64.h

## Purpose
Defines the SPARC64 IOMMU/ATU data structures, IOPTE format, context capacity, streaming-buffer state, and table-initialization entry point.

## Important APIs/Data Structures
- IOPTE bit macros: `IOPTE_VALID`, `IOPTE_64K`, `IOPTE_STBUF`, `IOPTE_INTRA`, `IOPTE_CONTEXT`, `IOPTE_PAGE`, `IOPTE_CACHE`, `IOPTE_WRITE`.
- Shared allocator integration through `struct iommu_map_table`.
- Hardware-facing structures: `iommu_arena`, `atu_iotsb`, `atu_ranges`, `atu`, `iommu`, and `strbuf`.
- Exported initializer `iommu_table_init()`.

## Control Flow
Initialization builds the DVMA table, page table, optional ATU range state, and context bitmap. DMA operations then allocate entries from `tbl`, program IOPTEs, and coordinate with the streaming buffer using `strbuf` registers and flush flags.

## Dependencies
- Includes `asm/iommu-common.h`.
- Depends on bitmap, spinlock, and `iopte_t` support from other SPARC64 headers.

## Integration Points
PCI and platform DMA subsystems on SPARC64 use these structures as the per-controller state object behind DMA map/unmap operations.

## Risks
The combination of context bits, page-size bits, and streaming-buffer state is error-prone. Bugs in dummy-page handling, context allocation, or flush synchronization can manifest as stale DMA translations or memory corruption under load.

## Test/Build Signals
Build signal is successful compilation of SPARC64 DMA/IOMMU code. Runtime signals are correct DMA under PCI/ATU devices, proper streaming-buffer flushing, and stable operation with large DVMA spaces.
