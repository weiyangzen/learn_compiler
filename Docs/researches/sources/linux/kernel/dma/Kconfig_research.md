# Research: sources/linux/kernel/dma/Kconfig

## Purpose
`kernel/dma/Kconfig` defines the configuration switches for the generic DMA mapping subsystem, direct mapping support, SWIOTLB, coherent pools, CMA, DMA API debugging, and the DMA map benchmark driver.

## Important APIs and Data Structures
- Core capability symbols include `NO_DMA`, `HAS_DMA`, `ARCH_DMA_ADDR_T_64BIT`, `ARCH_HAS_DMA_MAP_DIRECT`, `DMA_OPS_BYPASS`, and `DMA_OPS_HELPERS`.
- Synchronization and state symbols include `NEED_DMA_MAP_STATE`, `DMA_NEED_SYNC`, `ARCH_HAS_SYNC_DMA_FOR_CPU`, `ARCH_HAS_SYNC_DMA_FOR_DEVICE`, and related architecture hooks.
- Allocation support symbols include `DMA_DECLARE_COHERENT`, `DMA_COHERENT_POOL`, `DMA_GLOBAL_POOL`, `DMA_DIRECT_REMAP`, `ARCH_HAS_DMA_ALLOC`, and `DMA_CMA`.
- CMA sizing options include `CMA_SIZE_MBYTES`, `CMA_SIZE_PERCENTAGE`, selection mode, and `CMA_ALIGNMENT`.
- Debug/test symbols include `DMA_API_DEBUG` and `DMA_MAP_BENCHMARK`.

## Control Flow
The file is declarative. Kconfig dependency and select relationships decide which DMA source files are built by the Makefile and which code paths are compiled. The `if DMA_CMA` block exposes CMA sizing choices only when contiguous DMA memory support is enabled. `DMA_NEED_SYNC` is derived from architecture sync hooks, SWIOTLB, DMA ops, and debug needs.

## Dependencies
The configuration depends on architecture-provided symbols such as `HAVE_DMA_CONTIGUOUS`, `CMA`, `NUMA`, `OF`, `OF_RESERVED_MEM`, `MMU`, `ARCH_HAS_DMA_SET_UNCACHED`, and `ARCH_HAS_DMA_OPS`. Debugfs is required for `DMA_MAP_BENCHMARK`.

## Integration Points
These symbols drive compilation of files in `kernel/dma/Makefile` and select behavior in DMA mapping headers and architecture code. Boot parameters documented in the help text, such as `cma=`, `numa_cma=`, and `cma_pernuma=`, are parsed by `contiguous.c`.

## Risks
Misconfigured dependencies can produce unsupported DMA allocation paths, especially around non-coherent allocations where an architecture must provide uncached mappings, remapping, a global pool, or legacy arch allocation. Enabling `DMA_API_DEBUG` has documented performance cost. CMA sizing and alignment choices can reserve too much memory or fragment available contiguous memory.

## Test/Build Signals
Build signals are selected objects in `kernel/dma/Makefile`, presence of SWIOTLB/CMA/coherent-pool code, and compile-time availability of sync hooks. Runtime signals include CMA reservation messages, DMA API debugfs entries when enabled, and `/sys/kernel/debug/dma_map_benchmark` for benchmark support.
