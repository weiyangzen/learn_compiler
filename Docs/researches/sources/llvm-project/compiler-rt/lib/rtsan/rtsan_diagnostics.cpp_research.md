# Research: sources/llvm-project/compiler-rt/lib/rtsan/rtsan_diagnostics.cpp

## Purpose
Formats RTSan error reports and summaries, and supplies the stack unwinding implementation needed by this runtime.

## Important APIs/Data Structures
Implements `BufferedStackTrace::UnwindImpl`, internal `Decorator`, `GetErrorTypeStr`, `PrintDiagnostics`, and `PrintErrorSummary`. Uses `DiagnosticsInfo`, `DiagnosticsInfoType`, `SanitizerCommonDecorator`, and sanitizer_common reporting APIs.

## Control Flow
Stack unwinding obtains current thread stack bounds, chooses fast or slow unwind through sanitizer_common, and populates the trace. Diagnostics convert the info type to `unsafe-library-call` or `blocking-call`, print the decorated error line and reason, reset decoration, and report a summary under an already-held report lock.

## Dependencies
Depends on `rtsan_diagnostics.h`, sanitizer common flags, report decorators, stacktrace support, and report/summary functions.

## Integration Points
`rtsan.cpp` calls `PrintDiagnostics`, prints the stack, then calls `PrintErrorSummary` inside `ScopedErrorReportLock`. `rtsan_assertions.h` relies on the unwind implementation when building the stack for violations.

## Risks
`GetErrorTypeStr` has a hard `CHECK(false)` for unknown enum values, so adding new diagnostic types requires updating this file. Output text is part of death-test matching for some tests. This file copies a UBSan-style unwind hook, so divergence from sanitizer_common expectations could affect stack quality.

## Test/Build Signals
Functional and interceptor tests match `ERROR: RealtimeSanitizer: unsafe-library-call` and function-name report text. Dedicated diagnostics tests are not listed, so regressions may show up through death-test stderr matching.

