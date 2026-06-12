# Research: sources/gcc/libobjc/memory.c

## Purpose
`memory.c` centralizes allocation policy for the runtime so callers use one abstraction regardless of whether Boehm GC is enabled. It ensures low-level runtime code does not call raw `malloc`/`free` directly when collector-aware behavior is required.

## Important APIs/Data Structures
The exported functions are `objc_malloc`, `objc_atomic_malloc`, `objc_realloc`, `objc_calloc`, and `objc_free`. In GC builds they are thin wrappers over `GC_malloc`, `GC_malloc_atomic`, `GC_realloc`, and collector-cleared allocation; in non-GC builds they wrap the standard C allocator.

## Control Flow
Each allocation routine calls the selected allocator, checks for a null result, and routes failure to `_objc_abort("Virtual memory exhausted
")`. `objc_free` is a true `free()` only in non-GC builds; in GC builds it becomes a no-op because the collector owns object lifetime.

## Dependencies
This file depends on `OBJC_WITH_GC` from generated configuration, `objc-private/error.h` for fatal allocation failures, and `objc/runtime.h` for exported declarations. The GC-enabled path additionally depends on `<gc/gc.h>`.

## Integration Points
Nearly every listed runtime file relies on these wrappers indirectly through `objc_malloc`, `objc_calloc`, or `objc_realloc`, including `hash.c`, `init.c`, `gc.c`, `objc-sync.c`, and `objc-private/objc-list.h`. Its behavior therefore defines the memory-management semantics seen by internal containers and metadata structures.

## Risks
The semantic switch in `objc_free` is the main trap: code that assumes deallocation side effects or ownership release will behave differently under GC builds. Allocation failure is also unrecoverable by design, which keeps internal callers simple but turns transient memory pressure into process aborts.

## Test/Build Signals
Build success depends on the selected allocator API being available for the configured mode. Runtime signals are allocator consistency and the absence of mixed raw/collector allocations in internal structures; in GC builds, allocations should remain valid without explicit frees and `objc_free` should not corrupt collector-managed memory.
