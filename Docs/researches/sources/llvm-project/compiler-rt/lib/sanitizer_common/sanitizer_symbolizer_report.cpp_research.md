# Research: sources/llvm-project/compiler-rt/lib/sanitizer_common/sanitizer_symbolizer_report.cpp

## Purpose
Implements common sanitizer report helpers that rely on symbolized stack information. It handles error summaries, color decisions, writable-executable mmap warnings, fatal signal reports, and serialization of concurrent error reporting.

## Important APIs and Data Structures
Public functions include `SkipInternalFrames`, `ReportErrorSummary` overloads, `ReportMmapWriteExec`, `StartReportDeadlySignal`, `ReportDeadlySignal`, `HandleDeadlySignal`, and `ScopedErrorReportLock` methods. It uses `SignalContext`, `BufferedStackTrace`, `StackTrace`, `StackTracePrinter`, `Symbolizer`, `ReportFile`, and `SanitizerCommonDecorator`.

## Control Flow
Summary reporting symbolicates stack PCs, skips compiler-rt and runtime-internal frames, and falls back to the top frame or a locationless summary. Fatal signal handling prints an early catastrophic marker, locks report output, builds `SignalContext`, selects stack-overflow versus general deadly-signal formatting, unwinds, prints optional instruction bytes/registers, summarizes, and calls `Die`. `ScopedErrorReportLock` uses an atomic reporting thread id plus a spin mutex to avoid interleaved reports and exits immediately on same-thread nested bugs.

## Dependencies
The file depends on sanitizer common utilities, report file handling, flags, process maps, decorators, stack tracing, stack trace printing, and the symbolizer. POSIX-only portions include `sanitizer_posix.h` and `sys/mman.h`. Fuchsia and Go builds exclude substantial parts.

## Integration Points
Sanitizer tools call these helpers when reporting memory errors, deadly signals, and write-execute mappings. `ReportErrorSummary` feeds user-visible one-line summaries and alternate tooling integration. `HandleDeadlySignal` is connected to platform signal handlers and uses the common termination path through `Die`.

## Risks
Fatal-signal paths run in compromised process states, so allocation, unwinding, and symbolization can fail or recurse. The nested-report logic exits directly to avoid deadlock, which limits diagnostic detail. Internal-frame filtering is heuristic and path/module-name based. Optional memory and register dumps must avoid reading inaccessible memory.

## Test and Build Signals
Signals include lit tests for ASan/TSan fatal reports, summary lines, color modes, `dump_instruction_bytes`, `dump_registers`, stack overflow detection, and write-execute mmap warnings. Platform build coverage should include POSIX, Windows color disabling, Fuchsia exclusions, and Go exclusions.
