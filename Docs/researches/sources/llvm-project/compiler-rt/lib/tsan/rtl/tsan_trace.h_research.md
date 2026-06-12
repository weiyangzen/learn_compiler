# Research: sources/llvm-project/compiler-rt/lib/tsan/rtl/tsan_trace.h

## Purpose
This header defines the compact per-thread trace event format used to reconstruct stacks, mutex sets, and memory accesses for reports.

## Important APIs/data structures
It defines `EventType`, `Event`, `EventAccess`, `EventFunc`, `EventAccessExt`, `EventAccessRange`, `EventLock`, `EventUnlock`, `EventTime`, `TraceHeader`, `TracePart`, and `Trace`. Each event has strict bitfield sizes and `static_assert` layout checks.

## Control flow
Runtime tracing appends events to `TracePart::events`. Report replay dispatches first by `is_access`/`is_func`, then by `EventType`, reconstructing state from time, function, access, lock, and unlock events. `Trace` owns an intrusive list of parts and tracks current/final positions plus recycling thresholds.

## Dependencies
It depends on `tsan_defs.h`, intrusive lists, mutex sets, and stack trace definitions. It also depends on compressed address constants and epoch widths from TSan core definitions.

## Integration points
Memory access instrumentation writes these events, `tsan_rtl_report.cpp` replays them, and `tsan_rtl_thread.cpp` recycles trace parts when threads finish. Unit tests in `tsan_trace_test.cpp` validate part accounting and event behavior.

## Risks
The bitfield layouts are ABI-like internal contracts; small changes affect trace writer and replay logic. `TracePart::kAlignment` is tied to fast overflow checks. Trace recycling must preserve enough history for race reports while bounding memory.

## Test/build signals
`static_assert` checks catch event size drift. `tsan_trace_test.cpp` validates trace part lifecycle, recycling thresholds, and thread trace behavior.
