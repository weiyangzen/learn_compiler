# Research: sources/linux/drivers/staging/media/atomisp/pci/hmm/hmm.c

## Purpose
This file implements the high-level HMM API used by AtomISP CSS code to allocate ISP virtual memory, bind backing pages, copy data between host and ISP-visible memory, map buffers to userspace, translate ISP virtual addresses to physical addresses, and manage cached vmaps.

## Important APIs/Data Structures
Key APIs are `hmm_init`, `hmm_cleanup`, `__hmm_alloc`, `hmm_alloc`, `hmm_create_from_vmalloc_buf`, `hmm_free`, `hmm_check_bo`, `load_and_flush_by_kmap`, `load_and_flush`, `hmm_load`, `hmm_flush`, `hmm_store`, `hmm_set`, `hmm_virt_to_phys`, `hmm_mmap`, `hmm_flush_vmap`, `hmm_vunmap`. The global `bo_device` owns the HMM buffer-object device, `dummy_ptr` reserves address zero so valid allocations do not look like NULL, and `hmm_initialized` lazily gates setup.

## Control Flow
`hmm_init()` initializes the BO device over the ISP VM range and reserves a dummy byte. Allocation funnels through `__hmm_alloc()`: calculate page count, allocate a buffer object, allocate private or vmalloc-backed pages, bind the pages into the ISP MMU, and return the ISP virtual start. Free reverses that sequence. Load, store, set, and flush first find the BO containing the ISP pointer, validate allocation/binding state, prefer an existing vmap or temporary vmap, and fall back to per-page `kmap_local_page()` loops while flushing cache lines. Mapping helpers delegate to the BO layer for mmap/vmap/vunmap.

## Dependencies
The file depends on Linux memory mapping primitives, cache flushing, AtomISP device logging, `hmm_bo` buffer-object management, and the ISP MMU client selected by `sh_mmu_mrfld`.

## Integration Points
CSS memory manager callers use these functions for firmware buffers, frame/statistics transfers, and user mappings. The BO layer supplies address-space allocation and page/MMU binding, while higher CSS code sees opaque `ia_css_ptr` values.

## Risks
The API treats zero as invalid while the ISP VM range starts at zero, so the dummy allocation is essential. Lazy initialization can hide ordering bugs. Raw byte counts are trusted after locating the starting BO, so callers must avoid ranges that exceed the object. Cache flushing and cached/uncached vmap transitions are correctness-sensitive for CPU/ISP coherency.

## Test/Build Signals
Build requires the AtomISP HMM, BO, cacheflush, and ISP MMU pieces. Runtime tests should cover private allocation/free, vmalloc-backed allocation, load/store/set across page boundaries, cached and uncached vmap paths, mmap size validation, physical translation, cleanup after outstanding allocations, and failures from BO allocation or MMU map setup.
