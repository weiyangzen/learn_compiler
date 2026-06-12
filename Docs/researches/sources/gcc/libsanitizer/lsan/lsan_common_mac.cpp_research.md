# Research: sources/gcc/libsanitizer/lsan/lsan_common_mac.cpp

## Purpose
This file implements Darwin-specific LSan runtime hooks. It owns per-thread TLS storage for `disable_counter`, current-thread pointers, allocator caches, global-region scanning via dyld module ranges, and special scanning of Mach VM regions that hold libdispatch/Foundation/alloc-once roots.

## Important APIs/data structures
- `thread_local_data_t` stores `disable_counter`, `current_thread`, and `AllocatorCache` in a pthread-specific slot.
- `get_tls_val()` lazily allocates that block with `InternalAlloc`.
- `RegionScanState` and `SeenRegion` track which special VM regions have been encountered during Mach VM traversal.
- `ProcessGlobalRegions()` and `ProcessPlatformSpecificAllocations()` are the main platform scanners.

## Control flow
The TLS key is created once, and `restore_tid_data` preserves the main-thread record across destructor runs until LSan is done with it. Global scanning walks loaded modules, skips known section names that should not contain useful heap roots, and scans writable non-executable ranges. Platform allocation scanning recurses over Mach VM regions, marks special user-tagged regions reachable, optionally collects readable mapped regions for root-region intersection, and stops early once all required categories have been seen.

## Dependencies
This file depends on Mach VM APIs, `pthread`, `lsan_allocator.h`, and `sanitizer_allocator_internal.h`. It also uses `MemoryMappingLayout`/`LoadedModule` abstractions from sanitizer common code through `lsan_common.h`.

## Integration points
Other LSan files call `GetCurrentThread`, `SetCurrentThread`, and `GetAllocatorCache` on Darwin through this implementation. The common engine depends on its `ProcessGlobalRegions`, `ProcessPlatformSpecificAllocations`, `HandleLeaks`, and `LockStuffAndStopTheWorld` definitions.

## Risks
The section skip list is conservative and performance-oriented, so it can miss new system sections that should or should not be scanned. The libdispatch VM-region logic assumes contiguity after the first tagged region, which is an optimization with correctness risk if the OS layout changes. The pthread TLS destructor workaround is subtle and easy to break.

## Test/build signals
The file is compiled only under `CAN_SANITIZE_LEAKS && SANITIZER_APPLE`. Comments call out current limitations in `sanitizer_procmaps_mac`, which is a strong signal that Darwin-specific tests need to cover mmap-backed root regions separately from dyld image traversal.
