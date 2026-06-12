# Research: sources/gcc/libsanitizer/tsan/tsan_report.h

## Purpose
This header defines the report data model consumed by TSan's reporting pipeline. It provides the enums and structs used to describe races, locations, stacks, threads, mutexes, and higher-level report descriptors before they are formatted.

## Important APIs/data structures
- `ReportType` enumerates the supported report categories, including races, use-after-free variants, mutex misuse, signal issues, deadlocks, and thread leaks.
- `ReportStack` wraps a symbolized stack plus a `suppressable` flag.
- `ReportMop` describes a single memory operation with thread id, address, size, read/write/atomic metadata, optional external tag, mutex set, raw `StackTrace`, and resolved `ReportStack`.
- `ReportLocationType` and `ReportLocation` represent globals, heap blocks, stacks, TLS, and file descriptors.
- `ReportThread` stores logical thread identity, OS id, state, name, parent, creation stack, and suppression metadata.
- `ReportMutex` tracks a logical mutex id, address, and creation stack.
- `ReportDesc` is the aggregate container tying together stacks, mops, locations, mutexes, threads, unique tids, sleep stack, multiplicity count, and signal number.
- Public APIs are `PrintReport(const ReportDesc *)` and `PrintStack(const ReportStack *)`.

## Control flow
The runtime populates `ReportDesc` incrementally while constructing a report, usually through `ScopedReportBase` helpers declared in `tsan_rtl.h`. Once symbolization is complete, the filled descriptor is passed to `PrintReport` in `tsan_report.cpp`.

## Dependencies
This header depends on sanitizer internal definitions, stack-trace and symbolizer types, thread registry types, sanitizer vectors, and `tsan_defs.h` for TSan-specific ids such as `Tid`, `StackID`, and `ThreadType`.

## Integration points
`tsan_rtl.h` includes this file directly and exposes builder APIs that allocate and fill these structures. `tsan_report.cpp` is the rendering backend. Various runtime subsystems such as race reporting, mutex reporting, and thread-leak reporting all converge on this common representation.

## Risks
This is a central schema file, so field changes ripple across report construction, suppression logic, symbolization, and output formatting. The combination of raw and symbolized stack fields means lifecycle mistakes can leave reports partially filled or referencing stale stacks.

## Test/build signals
The API surface is compact and stable-looking, which is a signal that most test variation lives in the producers and renderer rather than this header. The absence of inline logic also means breakage usually appears as compile-time type mismatches when producers or consumers drift.
