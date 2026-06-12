# Research: sources/llvm-project/compiler-rt/lib/tsan/rtl/tsan_interface_java.cpp

## Purpose
This file implements TSan callbacks intended for JVM or mixed Java/C++ integrations. It lets a JVM describe Java heap ranges, object allocation/free/move events, finalizer synchronization, Java monitor operations, and raw acquire/release edges.

## Important APIs/Data Structures
The key structure is `JavaContext`, storing `heap_begin` and `heap_size` in a static placement-new buffer. `JavaHeapBlock` searches TSan metadata for Java heap blocks. Public APIs include `__tsan_java_init`, `__tsan_java_fini`, `__tsan_java_alloc`, `__tsan_java_free`, `__tsan_java_move`, `__tsan_java_find`, `__tsan_java_finalize`, Java mutex lock/unlock/read-lock variants, recursive monitor helpers, and Java acquire/release/release_store.

## Control Flow
Initialization calls `Initialize`, validates heap alignment and bounds, and records the heap context. Allocation delegates to `OnUserAlloc`; free calls `ctx->metamap.FreeRange`; move updates metadata with `MoveMemory` and clears destination shadow. Monitor callbacks model lock ownership with `MutexPostLock`, `MutexUnlock`, `MutexPostReadLock`, and recursive unlock/restore helpers. Raw synchronization callbacks forward to `Acquire`, `Release`, and `ReleaseStore`.

## Dependencies
It depends on `tsan_interface_java.h`, `tsan_rtl.h`, sanitizer internal/common helpers, placement new, stacktrace, and process maps. It also relies on memory metadata and shadow helpers from the TSan RTL.

## Integration Points
The file integrates a managed Java heap with TSan's native heap metadata and synchronization model. Plain memory accesses are expected to use the standard `__tsan_read/write` APIs, and volatile/atomic Java operations are expected to use `__tsan_atomic*`.

## Risks
The implementation assumes correctly aligned heap ranges and stop-the-world behavior for moves. Incorrect JVM callbacks can leave stale metadata or shadow state. `__tsan_java_fini` notes that it does not call atexit callbacks. Recursive monitor counts must be preserved exactly across wait operations.

## Test/Build Signals
Signals include Java lit tests mentioned by the header, heap allocation/free/find tests, GC compaction move tests, monitor synchronization tests, recursive wait/restore tests, finalizer happens-before tests, and mixed Java/C++ atomic access tests.
