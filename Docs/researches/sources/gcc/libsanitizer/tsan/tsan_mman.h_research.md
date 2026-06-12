# Research: sources/gcc/libsanitizer/tsan/tsan_mman.h

## Purpose
This header declares the allocator and memory-management helpers used by ThreadSanitizer interceptors and runtime internals.

## Important APIs/Data Structures
- Allocator lifecycle: `InitializeAllocator`, `InitializeAllocatorLate`, `ReplaceSystemMalloc`, `AllocatorProcStart`, `AllocatorProcFinish`, `AllocatorPrintStats`, `AllocatorLockBeforeFork`, `AllocatorUnlockAfterFork`.
- Global processor coordination: `GlobalProcessorLock`, `GlobalProcessorUnlock`.
- User allocation API family: `user_alloc_internal`, `user_free`, `user_alloc`, `user_calloc`, `user_realloc`, `user_reallocarray`, `user_memalign`, `user_posix_memalign`, `user_aligned_alloc`, `user_valloc`, `user_pvalloc`, `user_alloc_usable_size`.
- Hook invokers: `invoke_malloc_hook`, `invoke_free_hook`.
- Internal allocation helpers: `Alloc`, `FreeImpl`, plus templates `New`, `Free`, and `DestroyAndFree`.
- Constant `kDefaultAlignment`.

## Control Flow
- Declarative only: this header defines the interface consumed by interceptors and runtime helpers.
- The templates standardize TSan-internal object construction and destruction on top of the runtime allocator.

## Dependencies
- Only `tsan_defs.h` is required directly, which keeps allocator callers from pulling in the full implementation.

## Integration Points
- POSIX interceptors, C++ new/delete interceptors, and runtime support code include this header to use the allocator wrappers.
- The `New` and `DestroyAndFree` templates are used by small runtime utilities such as `DynamicMutexSet`.

## Risks
- Because both external-facing allocation interceptors and internal runtime bookkeeping depend on this API, signature drift here would create broad breakage.
- `user_free` explicitly does not accept null, so callers must maintain that precondition.

## Test/Build Signals
- The split between user allocation APIs and internal allocation APIs is a design signal that tests should exercise both intercepted program allocations and runtime-only object lifetimes.

