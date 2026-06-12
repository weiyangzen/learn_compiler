# Research: sources/gcc/libsanitizer/sanitizer_common/sanitizer_symbolizer_report.cpp

## Purpose
This file implements common reporting logic that sits above raw stack collection and symbolization. It decides how sanitizer failures are summarized, how deadly signals are printed, how optional diagnostic bytes/registers are dumped, and how concurrent reporting is serialized.

## Important APIs/Data Structures
- `SkipInternalFrames` and `FrameIsInternal`: classify sanitizer/runtime frames so summaries point at user code when possible.
- `ReportErrorSummary(...)`: overloads that convert `AddressInfo` or `StackTrace` into summary lines.
- `ReportMmapWriteExec`: emits warnings for writable-executable mappings.
- `StartReportDeadlySignal`, `ReportDeadlySignal`, and `HandleDeadlySignal`: shared fatal-signal reporting path on non-Fuchsia, non-Go targets.
- `ScopedErrorReportLock`: global serialization guard for report printing, backed by `reporting_thread_` and `mutex_`.

## Control Flow
- `ReportErrorSummary(const StackTrace*)` symbolizes frames from top to bottom, skips internal runtime frames when possible, and falls back progressively to the top frame or an unsymbolized summary.
- `ReportMmapWriteExec` checks protection flags, captures a stack with fast or slow unwinding depending on `common_flags()`, prints the warning, and emits a summary keyed as `w-and-x-usage`.
- `ReportDeadlySignalImpl` prints the high-level signal description, annotates common fault patterns such as null-page or non-executable-PC cases, unwinds the signal stack, optionally dumps instruction bytes and registers, and finishes with a summary.
- `HandleDeadlySignal` writes a catastrophic preamble directly to fd 2, acquires the scoped report lock, constructs `SignalContext`, emits the fatal report, prints `ABORTING`, and terminates through `Die()`.
- `ScopedErrorReportLock::Lock` uses an atomic owner slot to detect nested reporting in the same thread and aborts immediately instead of deadlocking.

## Dependencies
- Core reporting and symbolization interfaces: `sanitizer_stacktrace.h`, `sanitizer_stacktrace_printer.h`, `sanitizer_symbolizer.h`, `sanitizer_report_decorator.h`.
- POSIX-only helpers for `mmap` flags and proc maps when applicable.
- Runtime flags controlling summaries, colors, path stripping, unwinding mode, register dumps, and instruction-byte dumps.

## Integration Points
- Used by sanitizer runtimes that need human-readable fatal reports, summary lines, and W^X diagnostics.
- Consumes `Symbolizer::GetOrInit()` and `StackTracePrinter::GetOrInit()` output from the lower symbolization layers.
- Shares the `Die()` termination path defined in `sanitizer_termination.cpp`.

## Risks
- Internal-frame classification is heuristic and string-based, so toolchain path changes can shift which frame becomes the reported summary location.
- Fatal-signal reporting may run in compromised process states; the nested-report abort path acknowledges that trying to recover would risk deadlock.
- Optional instruction-byte dumping reads memory near the fault PC and depends on `IsAccessibleMemoryRange`.

## Test/Build Signals
- Platform gating is explicit: signal-heavy logic is excluded for Fuchsia and Go, and color support is disabled on Windows.
- Rich diagnostic branches and fallback behavior indicate high integration-test value, especially around summary rendering and fatal-signal scenarios.
- The direct catastrophic write preamble is a strong signal that this code is intended to work even when the regular reporting path is only partially intact.
