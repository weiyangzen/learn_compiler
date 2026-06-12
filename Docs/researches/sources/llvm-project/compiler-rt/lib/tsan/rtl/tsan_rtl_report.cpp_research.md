# Research: sources/llvm-project/compiler-rt/lib/tsan/rtl/tsan_rtl_report.cpp

## Purpose
This file builds and emits ThreadSanitizer reports. It symbolicates stacks, reconstructs historical access stacks by replaying trace events, applies suppressions and duplicate-stack filtering, classifies race variants, and exposes `__sanitizer_print_stack_trace`.

## Important APIs/data structures
Key APIs include `ShouldReport`, `ScopedReportBase`, `ScopedReport`, `OutputReport`, `ReportRace`, `RestoreStack`, `SymbolizeStackId`, and `PrintCurrentStack`. It works with `ReportDesc`, `ReportMop`, `ReportThread`, `ReportLocation`, `ReportMutex`, `Trace`, `TracePart`, `Event*`, `Shadow`, `MutexSet`, `VarSizeStackTrace`, `RacyStacks`, `FiredSuppression`, and `ThreadContext`.

## Control flow
Report construction starts with `ShouldReport`, then a `ScopedReport` accumulates memory accesses, threads, mutexes, and locations. `ReportRace` compares current and old `Shadow` accesses, filters expected, atomic, spurious, duplicate, and suppressed races, restores the old stack via `RestoreStack`, then calls `OutputReport`. `RestoreStack` locks the relevant slot and registry, finds the owning thread from the slot journal, snapshots trace bounds, and replays events with `TraceReplay` until it matches the target epoch/access. `OutputReport` symbolizes all deferred elements, tests stack/location suppressions, invokes `OnReport`, prints the report, calls `__tsan_on_report`, increments `ctx->nreported`, and may terminate.

## Dependencies
The file depends on sanitizer common allocation, symbolization, stack depot, flags, fd tracking, TSan runtime context, platform mapping, suppressions, sync metadata, and trace definitions. It requires `ctx` locks and thread registry invariants from the wider TSan runtime.

## Integration points
It is the reporting endpoint for memory race detection and thread leak finalization. It integrates with symbolization in `tsan_symbolize.*`, suppression matching in `tsan_suppressions.*`, metadata lookup in `tsan_sync.*`, thread lifecycle in `tsan_rtl_thread.cpp`, and trace event formats in `tsan_trace.h`. Tests can override `OnReport`; external users can hook `__tsan_on_report`.

## Risks
Lock ordering is delicate because report construction touches slots, thread registry, trace mutexes, and the global report mutex. Signal-context reporting avoids heap allocation in hot paths by using `alloca` and placement new. Trace replay can fail after trace part recycling, causing spurious-race suppression. Suppression hit accounting and duplicate-stack filtering must stay synchronized with symbolized stack semantics.

## Test/build signals
Relevant signals include TSan RTL tests for races, dead threads, vptr races, thread leaks, stack reporting, suppressions, and trace replay. Build sensitivity includes Apple-specific lock release before symbolization, Go exclusions, and `SANITIZER_INTERFACE_ATTRIBUTE` export of `__sanitizer_print_stack_trace`.
