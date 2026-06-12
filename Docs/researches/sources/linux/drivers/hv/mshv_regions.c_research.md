# Research: sources/linux/drivers/hv/mshv_regions.c

## Purpose
This file implements guest memory-region management for `mshv_root`. It creates region objects, pins or faults backing pages, maps and unmaps GPA pages through Hyper-V, supports encrypted-partition host-access changes, and handles movable memory invalidation for live-migration-style demand mapping.

## Important APIs/Data Structures
- `struct mshv_mem_region` is defined in `mshv_root.h` and stores GFN/uaddr ranges, map flags, type, refcount, MMU interval notifier, mutex, and page array.
- `mshv_region_create()`, `mshv_region_get()`, and `mshv_region_put()` manage region lifetime.
- `mshv_region_pin()`, `mshv_region_map()`, `mshv_region_unshare()`, and `mshv_region_share()` implement pinned/SNP mapping flows.
- `mshv_region_movable_init/fini()` install/remove an MMU interval notifier.
- `mshv_region_handle_gfn_fault()` faults and maps a chunk for movable regions.

## Control Flow
Region creation allocates a flexible page-pointer array, stores range metadata, and derives Hyper-V map flags from userspace memory flags. Pinned regions use batched `pin_user_pages_fast()` with `FOLL_LONGTERM`, optionally release host access for encrypted partitions, then map the populated pages. Mapping and host-access changes flow through `mshv_region_process_range()`, which skips missing pages and groups contiguous normal or 2 MB huge-page chunks before invoking hypercall handlers.

Movable regions register an MMU interval notifier and are initially mapped with no access by `mshv_root_main.c`. On a GPA intercept, `mshv_region_handle_gfn_fault()` aligns to `MSHV_MAP_FAULT_IN_PAGES`, faults pages with HMM, updates the page array, and remaps the GPA range with real permissions. MMU invalidation remaps the affected GPA range to no access and clears page pointers.

## Dependencies
The file depends on HMM, MMU interval notifier APIs, page pinning, vmalloc, krefs, Hyper-V mapping/access hypercalls declared in `mshv_root.h`, and architecture Hyper-V page constants.

## Integration Points
`mshv_root_main.c` creates regions from `MSHV_SET_GUEST_MEMORY`, selects pinned/movable/MMIO type, handles GPA intercepts by calling `mshv_region_handle_gfn_fault()`, and drops references on unmap or partition teardown. `mshv_root_hv_call.c` provides map/unmap and SPA host-access hypercall wrappers.

## Risks
Memory lifetime is high risk. Failure to invalidate a movable range can leave freed host pages mapped by the hypervisor. Encrypted partitions must regain host access before unpinning or host crashes are possible. Huge-page chunking requires strict alignment and supported page order. The destroy path intentionally refuses to unpin if sharing back fails.

## Test/Build Signals
Build requires `linux/hmm.h` and MMU notifier support. Runtime signals include successful pinned memory registration/unregistration, GPA intercepts that fault and remap movable memory, MMU invalidation warnings staying absent, and SNP partitions mapping/unmapping without host-access restoration failures.
