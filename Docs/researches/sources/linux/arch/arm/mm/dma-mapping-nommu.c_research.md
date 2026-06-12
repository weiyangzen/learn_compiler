# Research: sources/linux/arch/arm/mm/dma-mapping-nommu.c

## Purpose
- Implements the minimal ARM DMA sync/setup logic used when the architecture is built without the full MMU-based DMA remapping infrastructure.

## Important APIs/Data Structures
- `arch_sync_dma_for_device` and `arch_sync_dma_for_cpu`.
- `arch_setup_dma_ops` for setting `dev->dma_coherent` based on runtime cache/MMU state.
- Private cache hooks `dmac_map_area`/`dmac_unmap_area` from `dma.h` plus outer-cache operations.

## Control Flow
- For device ownership transitions, `arch_sync_dma_for_device` cleans or invalidates CPU cache state via `dmac_map_area` and then updates outer cache state with `outer_inv_range` or `outer_clean_range` depending on direction.
- For CPU ownership transitions, `arch_sync_dma_for_cpu` invalidates outer cache and unmaps CPU cache state for directions that can bring new device data back to the CPU.
- `arch_setup_dma_ops` marks devices coherent when cache/MMU support is absent, or follows the supplied `coherent` hint when the platform can enforce it.

## Dependencies
- Includes `asm/cachetype.h`, `asm/cacheflush.h`, `asm/outercache.h`, `asm/cp15.h`, and local `dma.h`.
- Relies on device DMA API structures from `linux/dma-map-ops.h`.

## Integration Points
- Slots into the generic DMA API as the architecture-specific cache-maintenance backend for non-MMU or lightweight MMU configurations.
- Uses the same `dmac_*` abstractions as the full ARM DMA mapping implementation.

## Risks
- Because the code operates directly on physical/virtual aliases, wrong direction handling will silently produce stale DMA buffers rather than immediate faults.
- The coherence heuristic in `arch_setup_dma_ops` is conservative but platform-sensitive; misclassification can either waste performance or expose corruption.

## Test/Build Signals
- Build selection depends on the nommu ARM DMA path.
- Runtime symptoms include drivers seeing old DMA payloads, missing device writes, or only-on-hardware cache coherency failures.
