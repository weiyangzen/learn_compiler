# Research: sources/llvm-project/compiler-rt/lib/lsan/lsan_common_mac.cpp

## Purpose
Implements Darwin-specific common LSan support. It handles pthread-key-based runtime TLS, scans Mach-O module ranges for globals, scans selected Mach VM regions used by system runtimes, and provides a simple stop-the-world wrapper.

## Important APIs/Data Structures
Important APIs and data structures include `thread_local_data_t`, `SeenRegion`, `RegionScanState`, `get_tls_val`, `GetCurrentThread`, `SetCurrentThread`, `GetAllocatorCache`, `ProcessGlobalRegions`, `ProcessPlatformSpecificAllocations`, `HandleLeaks`, and `LockStuffAndStopTheWorld`. `kSkippedSecNames` filters Mach-O sections unlikely to contain heap pointers.

## Control Flow
The flow lazily allocates per-thread LSan data via a pthread key, scans loaded modules for writable non-executable ranges unless skipped, then scans Mach VM regions tagged `VM_MEMORY_OS_ALLOC_ONCE`, `VM_MEMORY_FOUNDATION`, and `VM_MEMORY_LIBDISPATCH`. When root regions are active, it also builds readable VM ranges and asks common code to intersect and scan registered roots.

## Dependencies
Depends on Mach VM APIs, pthread keys, `lsan_allocator.h`, internal allocator support, sanitizer module maps, and common LSan declarations. It is compiled for `CAN_SANITIZE_LEAKS && SANITIZER_APPLE`.

## Integration Points
Integrates with the common scanner through `ScanGlobalRange`, `ScanRangeForPointers`, and `ScanRootRegions`; with standalone Darwin allocator code by exposing `GetAllocatorCache`; and with thread lifecycle by storing the current thread context in `thread_local_data_t`.

## Risks
Risks include section-filter mistakes, slow full VM recursion, missing non-contiguous libdispatch regions, pthread-key lifetime issues for the main thread, and false reachability from broad system-region scanning. Darwin intentionally avoids calling `Die()` from `HandleLeaks`.

## Test/Build Signals
Build signals are Apple-only Mach and pthread APIs plus the leak-capability gate. Tests should cover global scanning with skipped sections, dispatch/Foundation/alloc-once reachability, root regions inside mmap regions, and disable-counter underflow.

