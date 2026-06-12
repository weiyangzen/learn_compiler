# Research: sources/gcc/libsanitizer/hwasan/hwasan_report.cpp

## Purpose
Implements HWASan's main error reporting pipeline. It turns raw tag failures, invalid frees, and tail-magic corruption into human-readable diagnostics, stack traces, shadow dumps, and optional process termination.

## Important APIs/data structures
`ScopedReport` serializes report assembly, buffers emitted text, invokes the optional callback, and calls `Die()` on fatal paths. `SavedStackAllocations` snapshots a thread's stack ring buffer so reporting does not race with instrumented logging paths. `BaseReport` gathers common evidence: mismatch offset, copied shadow bytes, heap chunk metadata, live-thread stack snapshots, heap ring-buffer hits, and nearby overflow candidates. Derived report types are `InvalidFreeReport`, `TailOverwrittenReport`, and `TagMismatchReport`. Public entry points are `ReportInvalidFree`, `ReportTailOverwritten`, `ReportTagMismatch`, `ReportRegisters`, and `__hwasan_set_error_report_callback`.

## Control flow
Each public report constructor eagerly copies volatile state before printing. `BaseReport` first computes the first bad byte with `__hwasan_test_shadow`, then snapshots shadow memory, current heap chunk state, live thread allocation metadata, and nearby tagged objects. Destructors do the actual printing: banner, access mode, stack trace, address classification, shadow dump, register dump, Android help URL, and error summary. `ScopedReport` finalization then runs the report callback, optionally dumps the module map, and aborts on fatal reports.

## Dependencies
Depends on core HWASan runtime pieces such as `hwasan_allocator.h`, `hwasan_globals.h`, `hwasan_mapping.h`, `hwasan_thread.h`, and `hwasan_thread_list.h`. Uses sanitizer-common facilities for symbolization, stack depot lookups, decorators, mutexes, stack trace printing, and internal mmap storage. `dladdr` and ELF headers are used to recover global sizes without debug info.

## Integration points
Assembly tag-mismatch trampolines eventually reach `ReportTagMismatch` and pass a saved register frame for `ReportRegisters`. Heap history integration comes through `HeapAllocationsRingBuffer` and `HwasanChunkView`. Thread-local stack history integration comes through `Thread::stack_allocations()` and `hwasanThreadList().VisitAllLiveThreads(...)`. The public callback surface is `__hwasan_set_error_report_callback`.

## Risks
Report quality depends on symbolizer availability, stack depot integrity, and live-thread snapshots fitting the fixed local storage sizes. Heap/use-after-free diagnosis is heuristic when multiple ring-buffer entries can match the same untagged address. Global sizing falls back to ELF descriptors and may stay imprecise on unusual binaries. Fatal report destructors do significant work and assume low-level runtime helpers remain usable during error handling.

## Test/build signals
This file is always compiled as C++ runtime code, but several behaviors are platform-conditioned, especially Android help text and register formatting for AArch64/RISCV64. `ReportStats()` is currently a stub, which is a signal that not all reporting hooks are implemented. No direct unit test code lives here; the strongest build signals are successful linkage against symbolizer, stack depot, allocator, and architecture-specific report entry points.
