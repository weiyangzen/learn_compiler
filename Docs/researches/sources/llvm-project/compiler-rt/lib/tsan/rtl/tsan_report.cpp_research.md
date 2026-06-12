# Research: sources/llvm-project/compiler-rt/lib/tsan/rtl/tsan_report.cpp

## Purpose
This file formats and prints TSan reports. It converts `ReportDesc` structures into human-readable warnings for races, heap use-after-free, mutex misuse, deadlocks, signal issues, thread leaks, and Go-specific report forms.

## Important APIs/Data Structures
`Decorator` supplies colored output roles. `ReportDesc` and `ReportMop` constructors initialize report vectors and tags. Important helpers include `ReportTypeString`, `PrintStack`, `PrintMop`, `PrintLocation`, `PrintMutex`, `PrintThread`, `PrintSleep`, `ChooseSummaryStack`, and `PrintReport`. Go builds use a separate compact reporting path.

## Control Flow
`PrintReport` prints a separator and warning header, handles special deadlock cycle formatting when needed, prints stacks, memory operations, sleep synchronization hints, locations, mutex creation stacks, and thread creation stacks. It emits a summary through `ReportErrorSummary`, optionally dumps the process map, and closes the separator. For Go builds it prints only data race and deadlock formats tailored to goroutines.

## Dependencies
The file depends on report data declarations, platform helpers, runtime helpers, sanitizer file/report decorator utilities, stack trace printing, symbolized stack data, and external tag helpers such as `GetObjectTypeFromTag`.

## Integration Points
`OutputReport` and scoped report builders in other runtime files eventually call `PrintReport`. Mutex code, access reporting, fd reporting, thread leak detection, and suppressions all populate `ReportDesc` before this file formats it.

## Risks
The destructor notes memory leaking, which may be acceptable because reports are rare and process-level. Formatting depends on all `ReportType` enum values being handled. Deadlock formatting asserts that mutex and stack vector sizes match the selected `second_deadlock_stack` mode.

## Test/Build Signals
Signals include FileCheck-style report tests for race, external race, heap, TLS, stack, fd, mutex misuse, deadlock, signal, and thread leak reports. Tests should cover both symbolized and failed-stack cases and, where relevant, Go formatting.
