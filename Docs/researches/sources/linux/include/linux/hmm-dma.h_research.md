# Research: sources/linux/include/linux/hmm-dma.h

## Purpose
This header defines helper state and APIs for mapping HMM PFN arrays into DMA addresses, including IOVA and peer-to-peer DMA considerations.

## Important APIs/Data Structures
`struct hmm_dma_map` stores `dma_iova_state`, a PFN list, a DMA address list, and per-entry DMA entry size. APIs are `hmm_dma_map_alloc`, `hmm_dma_map_free`, `hmm_dma_map_pfn`, and `hmm_dma_unmap_pfn`.

## Control Flow
A device allocates a map for a number of entries, fills or consumes PFNs, maps a PFN at an index to a DMA address, and later unmaps/free entries. P2PDMA state can be supplied during individual PFN mapping.

## Dependencies
It includes `linux/dma-mapping.h` and forward-declares `dma_iova_state` and `pci_p2pdma_map_state`.

## Integration Points
It is intended for device drivers using HMM range fault results and needing DMA mappings for CPU, device-private, or P2P pages.

## Risks
PFN-to-DMA lifetime must track mmu notifier invalidation and device access. Entry size mismatches, failed partial maps, and P2PDMA bus-address handling can cause DMA to wrong memory.

## Test/Build Signals
Build HMM-capable drivers using this helper. Runtime tests should cover allocate/free, map/unmap success and failure, P2PDMA paths, repeated invalidation, and teardown with partially mapped ranges.
