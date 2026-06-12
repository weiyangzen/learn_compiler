# Research: sources/linux/drivers/staging/media/atomisp/include/hmm/hmm.h

## Purpose
This header defines the public Host Memory Manager interface used by atomisp CSS/ISP code to allocate, map, copy, flush, and free memory addressed by ISP virtual pointers. It abstracts the lower-level buffer-object and MMU machinery behind `ia_css_ptr` handles.

## Important APIs and Data Structures
The main API consists of `hmm_init()`, `hmm_cleanup()`, `hmm_alloc()`, `hmm_create_from_vmalloc_buf()`, `hmm_free()`, `hmm_load()`, `hmm_store()`, `hmm_set()`, `hmm_flush()`, `hmm_virt_to_phys()`, `hmm_vmap()`, `hmm_vunmap()`, `hmm_flush_vmap()`, and `hmm_mmap()`. `mmgr_NULL` and `mmgr_EXCEPTION` define special `ia_css_ptr` values. The header exposes the global `struct hmm_bo_device bo_device` used by the implementation.

## Control Flow
Callers initialize HMM once, allocate an ISP-visible virtual address, populate or read data through load/store/set helpers, optionally map the allocation into kernel or user virtual space, flush caches as needed, and finally free the allocation. The header comments require `hmm_vmap()`, `hmm_vunmap()`, `hmm_flush_vmap()`, and `hmm_mmap()` to receive the allocation start address returned by `hmm_alloc()`, not an interior pointer.

## Dependencies
It depends on kernel memory-management types, `hmm_common.h`, `hmm_bo.h`, and `ia_css_types.h` for `ia_css_ptr`. The implementation behind this interface depends on the HMM buffer-object device and ISP MMU mappings declared in the included headers.

## Integration Points
This is the high-level allocation API for atomisp firmware/CSS paths that need memory visible to the ISP. `hmm_mmap()` integrates HMM allocations with V4L2 mmap-style userspace exposure, while `hmm_vmap()` supports CPU access to ISP buffers. `hmm_virt_to_phys()` bridges ISP virtual addresses back to physical pages when required by lower layers.

## Risks
Passing non-start ISP addresses to map/unmap/mmap APIs violates the documented contract and can make buffer lookup ambiguous. Cache maintenance is explicit, so missing `hmm_flush()` or `hmm_flush_vmap()` can expose stale data between CPU and ISP. The global `bo_device` means initialization order and teardown ordering matter. `mmgr_EXCEPTION` is an all-ones pointer cast, so callers must not confuse it with a valid allocation.

## Test and Build Signals
Build coverage requires successful inclusion with HMM BO and IA CSS type headers. Runtime signals include successful HMM initialization, nonzero `ia_css_ptr` allocation, correct copy semantics for load/store/set, valid physical translation, successful vmap/vunmap and mmap operations only for allocation starts, and clean teardown without leaked BO mappings.
