# Research: sources/llvm-project/compiler-rt/lib/tsan/rtl/tsan_report.h

## Purpose
This header defines the report model consumed by TSan report construction and printing. It describes report types, memory operations, locations, threads, mutexes, and the top-level report descriptor.

## Important APIs/Data Structures
`ReportType` enumerates all report categories. `ReportStack` wraps symbolized frames plus suppressability. `ReportMop` describes a memory operation, including tid, address, size, write/atomic flags, external tag, held mutex set, raw stack trace, and symbolized stack. `ReportLocation` covers global, heap, stack, TLS, and fd locations. `ReportThread` and `ReportMutex` capture thread and mutex report metadata. `ReportDesc` owns vectors for stacks, mops, locations, mutexes, threads, unique tids, sleep stack, count, signum, and external tag.

## Control Flow
The header has no implementation control flow beyond constructors/destructor declarations. Report builders allocate and populate these structures, then `PrintReport` and `PrintStack` consume them.

## Dependencies
It depends on sanitizer internal definitions, stacktrace and symbolizer types, thread registry types, sanitizer `Vector`, and `tsan_defs.h`.

## Integration Points
`tsan_rtl.h` exposes `ScopedReportBase` APIs that populate these structures. `tsan_report.cpp` formats them. Mutex, access, fd, and thread runtime files use these types to create concrete diagnostics.

## Risks
Most members are raw pointers or sanitizer vectors with manual ownership conventions, so allocation lifetime is controlled by report-building code. The copy constructor and assignment are private to prevent accidental copying, but the destructor implementation currently does not reclaim all pointed-to allocations.

## Test/Build Signals
Compilation catches mismatches between enum values and report formatting switch statements. Runtime report tests validate that every populated field appears correctly in diagnostics and suppressions can identify suppressable stacks/locations/threads.
