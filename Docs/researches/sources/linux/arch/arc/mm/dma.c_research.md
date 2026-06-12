# Research: sources/linux/arch/arc/mm/dma.c

## Purpose
Provides ARC architecture hooks for coherent-buffer preparation and non-coherent DMA cache synchronization policy.

## Important APIs/Data Structures
- Public hooks are `arch_dma_prep_coherent()`, `arch_sync_dma_for_device()`, `arch_sync_dma_for_cpu()`, and `arch_setup_dma_ops()`.
- All logic is expressed in terms of physical addresses and `enum dma_data_direction`.

## Control Flow
- Coherent-buffer preparation always writeback-invalidates the backing page to evict stale cached lines before DMA ownership changes.
- Device sync chooses writeback, invalidate, or writeback+invalidate depending on direction.
- CPU sync only invalidates on `FROM_DEVICE` and `BIDIRECTIONAL`, accounting for speculative CPU fills.
- DMA-op setup marks devices coherent only when ARCv2 IOC hardware exists, is enabled, and the device is flagged coherent.

## Dependencies
- Depends on cache-maintenance exports from `cache.c`.
- Uses `ioc_enable` and `is_isa_arcv2()` policy from ARC cache/setup code.

## Integration Points
- Called by generic DMA-mapping code for ARC devices.
- Per-device coherence decision affects whether generic direct DMA ops invoke cache maintenance at all.

## Risks
- Incorrect direction handling causes classic DMA coherency bugs: stale device reads or stale CPU reads.
- IOC/highmem constraints are enforced elsewhere, so this file assumes the global policy is already coherent.

## Test/Build Signals
- Runtime signals include correct device I/O without manual driver-side cache workarounds.
- Device probe logs from `arch_setup_dma_ops()` expose whether coherent or non-coherent ops were selected.
