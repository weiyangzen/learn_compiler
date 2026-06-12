# Research: sources/gcc/libsanitizer/sanitizer_common/sanitizer_symbolizer_report_fuchsia.cpp

## Purpose
This file provides the Fuchsia/markup-mode implementation of the common deadly-signal reporting hooks. Its behavior is intentionally minimal because fatal diagnostics are expected to be handled by the platform’s markup-oriented logging pipeline rather than the traditional sanitizer signal printer.

## Important APIs/Data Structures
- `StartReportDeadlySignal()`
- `ReportDeadlySignal(...)`
- `HandleDeadlySignal(...)`

## Control Flow
- All three functions are defined as empty stubs.
- The shared reporting layer can still link against these symbols, but no in-process fatal-signal formatting occurs through this file when `SANITIZER_SYMBOLIZER_MARKUP` is active.

## Dependencies
- Gated by `SANITIZER_SYMBOLIZER_MARKUP`.
- Includes only `sanitizer_common.h` besides the platform header because it needs type compatibility with the shared interfaces.

## Integration Points
- Replaces the richer implementation from `sanitizer_symbolizer_report.cpp` on markup/Fuchsia builds.
- Works in tandem with the markup symbolizer and Fuchsia logging stack, which are expected to carry the diagnostic context externally.

## Risks
- Because the functions are no-ops, any consumer expecting the usual sanitizer fatal report text on this platform will not get it.
- Correctness depends on higher-level Fuchsia infrastructure already emitting sufficient crash metadata.

## Test/Build Signals
- The stub implementation is itself the main signal: this behavior is deliberate, not missing.
- Build validation is mostly linkage validation, ensuring the shared report API is satisfied in markup-enabled configurations.
