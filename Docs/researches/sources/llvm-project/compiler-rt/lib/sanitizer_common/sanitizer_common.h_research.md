# Research: sources/llvm-project/compiler-rt/lib/sanitizer_common/sanitizer_common.h

## Purpose

This header is the central shared declaration point for sanitizer runtimes. It defines common constants, global state accessors, memory-mapping APIs, internal allocation utilities, reporting APIs, OS abstraction hooks, math helpers, containers, module metadata, signal context, and miscellaneous runtime helpers.

## Important APIs/Data Structures

Major declarations include page-size and VMA helpers, thread/TLS queries, mmap/mprotect/shadow-memory functions, `ReservedAddressRange`, memory-profile parsing, `LowLevelAllocator`, printing/reporting functions, `ScopedErrorReportLock`, memory accessibility helpers, binary/process/environment helpers, exit/report callbacks, signal handling APIs, math helpers (`RoundUpTo`, `Log2`, `Min`, `Max`), `InternalMmapVectorNoCtor`, `InternalMmapVector`, `InternalScopedString`, sorting/lower-bound helpers, `ModuleArch`, `LoadedModule`, `ListOfModules`, logging hooks, `SignalContext`, `RunOnDestruction`, `StackDepotStats`, random helpers, and placement new for `LowLevelAllocator`.

## Control Flow

Most functions are declarations implemented by platform-specific or common `.cpp` files. Inline helpers provide cached page/CPU lookup, verbosity atomics, bit scans, alignment arithmetic, heap sort, lower bound, deduplication, module-architecture string conversion, scope-exit cleanup, and simple random number generation. `InternalMmapVectorNoCtor` grows by mmaping a larger page-rounded buffer, copying POD elements, and unmapping the old buffer.

## Dependencies

It includes `sanitizer_flags.h`, `sanitizer_internal_defs.h`, `sanitizer_libc.h`, `sanitizer_list.h`, and `sanitizer_mutex.h`. Many declarations require platform implementations in other sanitizer_common source files.

## Integration Points

This header is included throughout compiler-rt sanitizer runtimes. Allocators use mapping, math, stats, and vector utilities; reporting uses locks and formatting functions; symbolizers use module structures; signal handlers use `SignalContext`; platform layers implement OS abstractions declared here.

## Risks

Because this is a central dependency, changes have wide build impact across platforms and sanitizer tools. `InternalMmapVectorNoCtor` supports only POD types and manually manages mmap storage. Cached globals such as page size and CPU count are initialized lazily without complex synchronization. Inline ABI-sensitive helpers must remain compatible with low-level sanitizer constraints and avoid standard-library dependencies.

## Test/Build Signals

Signals include full compiler-rt sanitizer builds across supported OS/architecture combinations, common unit tests for math/vector/string/module utilities, signal handling tests, shadow-memory mapping tests, report-lock tests, and sanitizer runtime integration tests that include this header transitively.
