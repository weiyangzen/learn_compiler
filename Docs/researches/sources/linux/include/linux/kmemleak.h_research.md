# Research: sources/linux/include/linux/kmemleak.h

## Purpose
This header declares kmemleak allocation/free annotations and scanner controls used by allocators and subsystems to help the kernel memory leak detector track reachable objects.

## Important APIs/Data Structures
Allocation annotations include `kmemleak_alloc()`, `kmemleak_alloc_percpu()`, `kmemleak_vmalloc()`, and `kmemleak_alloc_phys()`. Free/update/control annotations include `kmemleak_free()`, `kmemleak_free_part()`, `kmemleak_free_percpu()`, `kmemleak_update_trace()`, `kmemleak_not_leak()`, `kmemleak_transient_leak()`, `kmemleak_ignore()`, `kmemleak_scan_area()`, `kmemleak_no_scan()`, and physical-memory variants.
Inline recursive helpers honor `SLAB_NOLEAKTRACE`, and `kmemleak_erase()` clears pointer slots.

## Control Flow
Allocators notify kmemleak when memory becomes allocated and when it is freed or partially freed. Subsystems can mark objects ignored, non-leaks, transient, or non-scannable. Disabled builds compile every annotation to a no-op.

## Dependencies
It depends on slab flags, vmalloc area declarations, GFP flags, percpu annotations, physical address types, and `CONFIG_DEBUG_KMEMLEAK`.

## Integration Points
Allocator, vmalloc, percpu, and physical reservation code call these hooks. Scanner behavior is tuned by subsystem annotations for intentional retention or embedded pointers.

## Risks
Missing allocation/free annotations create false positives or false negatives. Recursive helpers must honor `SLAB_NOLEAKTRACE`. Erasing pointer slots may hide reachability intentionally, so it should be used only for stale pointers.

## Test/Build Signals
Build with and without `CONFIG_DEBUG_KMEMLEAK`. Runtime signals include expected leak reports, no reports for ignored/not-leak objects, correct percpu/vmalloc tracking, and clean behavior for partial frees.
