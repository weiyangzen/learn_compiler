# Research: sources/linux/drivers/iommu/iommu-pages.c

## Purpose
Provides centralized allocation, freeing, accounting, and cache-coherency handling for IOMMU page-table pages and related per-domain memory.

## Important APIs/Data Structures
Exports `iommu_alloc_pages_node_sz()`, `iommu_free_pages()`, `iommu_put_pages_list()`, `iommu_pages_start_incoherent()`, `iommu_pages_start_incoherent_list()`, `iommu_pages_stop_incoherent_list()`, and `iommu_pages_free_incoherent()`. Uses `struct ioptdesc` from `iommu-pages.h`, overlaid onto `struct page`.

## Control Flow
Allocation rejects highmem, rounds size to an order, allocates a zeroed folio on the requested NUMA node, initializes `ioptdesc::incoherent`, and updates `NR_IOMMU_PAGES` and `NR_SECONDARY_PAGETABLE` accounting. Free reverses accounting and drops the folio. List free walks `iommu_pages_list`. Incoherent start either flushes cache directly on x86-style builds or DMA maps the page and verifies the DMA address equals the physical address; stop/free undo DMA mappings where needed.

## Dependencies
Depends on folio/page APIs, NUMA allocation, memory accounting, DMA mapping, and header architecture selection for `IOMMU_PAGES_USE_DMA_API`.

## Integration Points
Used by Intel PASID/IR/PRQ allocation and generic io-pgtable backends for page-table memory. Provides accounting visible to kernel memory statistics as IOMMU/secondary page-table pages.

## Risks
`struct ioptdesc` layout must continue matching selected `struct page` fields; static assertions guard this. Incoherent DMA handling assumes direct DMA addresses and warns/errors otherwise. Callers must free with matching helpers and not pass highmem allocations.

## Test/Build Signals
Build covers layout static assertions. Runtime signals are correct node accounting deltas, successful page-table allocation/free, and no incoherent-state warnings during non-coherent page-table use.
