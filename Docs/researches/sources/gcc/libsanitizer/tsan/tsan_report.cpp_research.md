# Research: sources/gcc/libsanitizer/tsan/tsan_report.cpp

## Purpose
This file formats finalized TSan report objects into human-readable diagnostics. It turns report descriptors, stacks, mutex metadata, thread information, and locations into the canonical console output for races, mutex misuse, deadlocks, signal issues, and thread leaks.

## Important APIs/data structures
- `Decorator` extends `SanitizerCommonDecorator` to apply color/style categories for accesses, threads, locations, sleep-based synchronization, and mutexes.
- `ReportDesc`, `ReportMop`, `ReportLocation`, `ReportMutex`, and `ReportThread` are consumed from `tsan_report.h`; their constructors here only initialize containers and default state.
- `ReportTypeString` maps `ReportType` plus `external_tag` into the top-level warning text.
- Formatting helpers include `PrintStack`, `PrintMutexSet`, `PrintMop`, `PrintLocation`, `PrintMutex`, `PrintThread`, `PrintSleep`, `ChooseSummaryStack`, and `SkipTsanInternalFrames`.
- `PrintReport` is the public renderer. It has separate formatting logic for C/C++ and Go builds.

## Control flow
Report construction happens elsewhere; this file is pure presentation. `PrintReport` prints a header, chooses the report-specific prologue, emits stacks or lock cycles, prints memory operations, synthetic sleep synchronization, locations, mutex metadata, and thread descriptions, then optionally emits a summary frame through `ReportErrorSummary` and dumps the process map when configured. The Go half of the file uses a smaller output vocabulary tailored to races and deadlocks.

## Dependencies
This file depends on `tsan_report.h`, `tsan_platform.h`, `tsan_rtl.h`, and sanitizer-common formatting utilities such as file/report decorators and stack-trace printers. It also relies on helper hooks from the core runtime, including `GetObjectTypeFromTag`, `GetReportHeaderFromTag`, `StripModuleName`, and `common_flags()`.

## Integration points
`OutputReport` and report-building logic in the runtime call `PrintReport` after symbolization and suppression decisions are complete. The structure fields filled by `ScopedReportBase` in `tsan_rtl.h` determine everything this renderer can print. `ReportErrorSummary` output influences upstream test harnesses and sanitizer summary parsing.

## Risks
Although this file does not decide whether a bug exists, it strongly affects debuggability. Wrong handling of external tags, stack omission, or thread/mutex descriptions can make true reports hard to interpret. The C/C++ and Go branches also diverge substantially, so fixes in one formatting path may not automatically carry to the other.

## Test/build signals
The `#if !SANITIZER_GO` split is the main build signal. The code honors runtime flags like `second_deadlock_stack`, `print_module_map`, `symbolize_vs_style`, and `strip_path_prefix`, so report output is expected to vary in tests based on option settings. The call to `ReportErrorSummary` is also an important integration signal for sanitizer test baselines.
