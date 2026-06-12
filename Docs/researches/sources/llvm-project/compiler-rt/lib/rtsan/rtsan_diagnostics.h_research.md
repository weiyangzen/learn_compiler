# Research: sources/llvm-project/compiler-rt/lib/rtsan/rtsan_diagnostics.h

## Purpose
Declares RTSan diagnostic metadata and report-printing functions.

## Important APIs/Data Structures
Defines enum class `DiagnosticsInfoType` with `InterceptedCall` and `BlockingCall`, struct `DiagnosticsInfo` with type, function name, PC, and BP, plus `PrintDiagnostics` and `PrintErrorSummary` declarations.

## Control Flow
No executable flow is present. Runtime notification paths construct `DiagnosticsInfo` and pass it through assertion/reporting code.

## Dependencies
Depends on sanitizer_common common and internal definitions for `uptr` and `BufferedStackTrace` declarations.

## Integration Points
Included by `rtsan.cpp`, `rtsan_assertions.h`, and tests that construct diagnostics. It is the typed contract between violation detection and formatted reporting.

## Risks
Adding a diagnostic type requires updates in `rtsan_diagnostics.cpp` and tests. `func_name` is a raw pointer and must remain valid for reporting and suppression matching.

## Test/Build Signals
`rtsan_test_assertions.cpp` uses `DiagnosticsInfo` directly, and death tests validate formatted output downstream.

