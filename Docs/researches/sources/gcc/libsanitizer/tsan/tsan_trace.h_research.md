# Research: sources/gcc/libsanitizer/tsan/tsan_trace.h

## Purpose
Defines the binary event log format used by ThreadSanitizer to record per-thread memory accesses, function entries/exits, locks, unlocks, and epoch changes for later replay.

## Important APIs/Data Structures
- Key types: `EventType`, `Event`, `EventAccess`, `EventFunc`, `EventAccessExt`, `EventAccessRange`, `EventLock`, `EventUnlock`, `EventTime`, `Trace`, and 2 more.
- Key APIs/symbols: `mtx`.
- Key macros/constants: `TSAN_TRACE_H`.

## Control Flow
The file is declarative but it encodes the trace protocol: compact one-word or two-word event layouts, sentinel `NopEvent`, and `TracePart` chunking rules that let replay walk stable arrays efficiently. `Trace` then ties those parts to per-thread storage and recycling policy.

## Dependencies
Visible source dependencies: `"tsan_defs.h"`, `"tsan_ilist.h"`, `"tsan_mutexset.h"`, `"tsan_stack_trace.h"`. Important compile/runtime gates: `TSAN_TRACE_H`, `SANITIZER_GO`.

## Integration Points
Trace replay in `tsan_rtl_report.cpp` and logging in the access/mutex runtime both depend on these exact layouts. The trace part size, alignment, and minimum retained parts also affect memory use and how far back reports can reconstruct history.

## Risks
This is a highly tuned compression format, so changing bit widths or alignment without coordinated updates breaks replay or wastes huge amounts of memory. The comments make clear that even unused bitfields matter for generated code quality.

## Test/Build Signals
The `static_assert` checks are the first line of defense. Runtime signals come from stack restoration, race reconstruction depth, and memory-footprint behavior under many-thread workloads.
