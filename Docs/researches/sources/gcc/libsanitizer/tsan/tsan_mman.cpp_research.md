# Research: sources/gcc/libsanitizer/tsan/tsan_mman.cpp

## Purpose
This file implements ThreadSanitizer’s allocator integration layer for both user-visible allocations and internal runtime allocations. It ties allocator events to shadow/meta-memory management, reporting, fork-safety, and exported sanitizer allocator statistics.

## Important APIs/Data Structures
- `MapUnmapCallback` releases shadow and meta-shadow memory when large mappings are unmapped.
- `Allocator` singleton storage in `allocator_placeholder`.
- `GlobalProc` provides a global `Processor`, a mutex around it, and a synthetic `CheckedMutex` representing internal allocator locking for deadlock detection.
- Initialization and lifecycle APIs: `InitializeAllocator`, `InitializeAllocatorLate`, `AllocatorProcStart`, `AllocatorProcFinish`, `AllocatorLockBeforeFork`, `AllocatorUnlockAfterFork`.
- User allocation APIs: `user_alloc_internal`, `user_alloc`, `user_calloc`, `user_realloc`, `user_reallocarray`, `user_memalign`, `user_posix_memalign`, `user_aligned_alloc`, `user_valloc`, `user_pvalloc`, `user_free`, `user_alloc_usable_size`.
- Metadata hooks: `OnUserAlloc`, `OnUserFree`, `invoke_malloc_hook`, `invoke_free_hook`.
- Internal allocation helpers: `Alloc`, `FreeImpl`.

## Control Flow
- Allocator initialization configures null-return behavior, release-to-OS policy, and max allowed user allocation size.
- `ScopedGlobalProcessor` temporarily wires a thread without a processor to `global_proc()->proc`, mainly for late/early/free-like contexts.
- `user_alloc_internal` validates size/alignment, checks RSS limits, allocates from the per-processor cache, updates allocator OOM state if needed, records the allocation in metamap, and optionally reports signal-unsafe usage.
- `OnUserAlloc` creates an `MBlock` in metamap and either imitates initialization writes or resets shadow memory.
- `user_free` and `OnUserFree` free both allocator and metamap state, with special handling for early/late thread lifetime and slot ownership.
- Exported `__sanitizer_get_*` functions and `__tsan_on_thread_idle` expose allocator statistics and cache flushing to outside consumers.

## Dependencies
- Heavy use of sanitizer allocator infrastructure, stack depot, allocator reports, and common helpers.
- Runtime state from `tsan_rtl.h`, report types from `tsan_report.h`, flags from `tsan_flags.h`, and public hooks from `tsan_interface.h`.

## Integration Points
- POSIX/C++ allocator interceptors call these wrappers instead of touching the allocator directly.
- The metamap and shadow-memory subsystems depend on `OnUserAlloc`/`OnUserFree` to keep allocation metadata aligned with race tracking.
- Fork handling uses the explicit lock/unlock APIs around the allocator and stack depot.

## Risks
- This file sits at the intersection of allocation, metadata, reporting, and fork safety; bugs can manifest as false races, deadlocks, or allocator corruption.
- Some paths intentionally run before thread initialization or after finalization, making ordering assumptions subtle.
- Signal-unsafe allocation reporting is best-effort and interacts with platform-specific reporting lock constraints.

## Test/Build Signals
- The presence of exported `__sanitizer_*` queries suggests interoperability with external tooling and tests.
- Apple-specific branches around fork-time locking show platform variance that deserves coverage.
- Numerous fatal-report paths for OOM, overflow, and invalid alignment indicate checked behavior is part of the intended contract.

