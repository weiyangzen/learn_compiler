# Research: sources/gcc/libsanitizer/tsan/tsan_interface_java.cpp

## Purpose
This file implements the JVM-facing ThreadSanitizer interface used to model Java heap allocations, GC moves, finalization synchronization, Java mutex-like objects, and explicit acquire/release events in mixed Java/C++ programs.

## Important APIs/Data Structures
- `JavaContext` stores the configured heap base and size.
- `jctx` is a singleton placement-new instance backed by `jctx_buf`.
- Exported lifecycle and heap functions: `__tsan_java_init`, `__tsan_java_fini`, `__tsan_java_alloc`, `__tsan_java_free`, `__tsan_java_move`, `__tsan_java_finalize`, `__tsan_java_find`.
- Exported synchronization functions: `__tsan_java_mutex_lock/unlock`, read-lock variants, recursive lock/unlock variants, and `__tsan_java_acquire/release/release_store`.
- Helper `JavaHeapBlock` searches metamap metadata for an allocated Java heap block.

## Control Flow
- `__tsan_java_init` initializes the runtime, validates heap bounds/alignment, and records the managed heap range.
- Allocation and free callbacks validate the address range and then delegate to `OnUserAlloc` or `ctx->metamap.FreeRange`.
- `__tsan_java_move` runs during stop-the-world GC-style moves: it migrates metamap metadata, then clears destination shadow memory rather than moving the old trace addresses.
- `__tsan_java_find` linearly scans the aligned heap range for the next allocated block in metamap state.
- Finalization establishes synchronization by calling `AcquireGlobal`.
- Java lock and volatile-style hooks map directly to the same runtime mutex/acquire/release primitives used by native code.

## Dependencies
- Public declarations from `tsan_interface_java.h`.
- Runtime core from `tsan_rtl.h`.
- Sanitizer common helpers for placement new, stack traces, common utilities, and proc maps.

## Integration Points
- Intended to be called from inside a JVM or Java runtime shim, as the header comment states.
- Shares allocator and synchronization metadata with the native TSan runtime, allowing mixed-language race detection.
- The header explicitly points JVMs to the native memory-access ABI and atomic ABI for other categories of events.

## Risks
- Heap-range validation is strict; a JVM must present aligned heap bounds and keep all reported objects inside that interval.
- `__tsan_java_move` assumes it is not concurrent with ordinary accesses and mutex operations, so callers must invoke it in a stop-the-world phase.
- `__tsan_java_find` is a linear scan and therefore looks diagnostic or maintenance-oriented rather than cheap enough for frequent hot-path use.

## Test/Build Signals
- The header comment references `lit_tests/java_*.cpp`, which is a direct signal that this API has dedicated mixed-language tests elsewhere.
- Debug assertions (`DCHECK_*`) throughout the file indicate many integration failures are expected to surface first in checked builds.

