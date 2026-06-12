# Research: sources/llvm-project/compiler-rt/lib/msan/msan_report.cpp

## Purpose
Implements MSan diagnostic reporting for use-of-uninitialized-value warnings, expected-warning failures, origin explanations, statistics, and shadow memory dumps.

## Important APIs/Data Structures
Key APIs include `ReportUMR`, `ReportExpectedUMRNotFound`, `ReportStats`, `ReportAtExitStatistics`, `DescribeMemoryRange`, and `ReportUMRInsideAddressRange`. Internal helpers include `Decorator`, `DescribeStackOrigin`, `DescribeOrigin`, and `OriginSet` for compact per-line origin labels.

## Control Flow
`ReportUMR` locks reporting, prints a warning and stack, decodes origin information when available, and emits an error summary. `DescribeOrigin` walks chained origins, then prints stack or heap/deallocation/poison/destructor/padding origin details based on stack trace tags. `DescribeMemoryRange` scans shadow bytes around a user range, optionally maps origin IDs to letters, and prints detailed origin descriptions.

## Dependencies
Depends on MSan flags, origin, chained-origin depot, sanitizer_common reporting/decorators/mutex/symbolizer/stackdepot/stacktrace printer, and stack-origin lookup from `msan.cpp`.

## Integration Points
Called by warning paths in `msan.cpp`, address-range checks in interceptors, platform atexit reporting, and debugging APIs such as `__msan_print_shadow`.

## Risks
Reporting must avoid races via `ScopedErrorReportLock`. Origin IDs may be invalid or truncated, so diagnostics need graceful fallback. Verbose memory range printing reads shadow/origin memory directly and relies on valid app-address mapping.

## Test/Build Signals
MSan lit/unit tests usually match warning text, origin stacks, and summary output. `ReportStats` exposes StackDepot and ChainedOriginDepot counts when origin tracking is enabled.
