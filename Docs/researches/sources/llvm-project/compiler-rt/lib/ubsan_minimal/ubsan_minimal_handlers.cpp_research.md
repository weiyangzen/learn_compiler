# Research: sources/llvm-project/compiler-rt/lib/ubsan_minimal/ubsan_minimal_handlers.cpp

## Purpose

`ubsan_minimal_handlers.cpp` implements the compact UBSan minimal runtime handlers used when diagnostic richness is traded for small runtime size.

## Important APIs and Data Structures

It defines message formatting helpers, caller-PC deduplication storage, weak reporting hooks `__ubsan_report_error`, `__ubsan_report_error_preserve`, `__ubsan_report_error_fatal`, platform-specific abort-message handling, `CheckFailed()`, and handler symbols generated through macros for minimal check kinds.

## Control Flow

A minimal handler records or preserves caller PCs, formats a short `ubsan: <kind>` message with the caller address, emits it through Android, Emscripten, or stderr/printf paths, and fatal variants abort after optionally setting an abort message.

## Dependencies

It depends on sanitizer atomic/common definitions, `sanitizer_minimal_interface.inc`, platform I/O/abort facilities, Android abort-message support, and macro-generated handler lists.

## Integration Points

The CMake file builds this as the minimal UBSan runtime linked by Clang's minimal sanitizer mode.

## Risks

The deduplication cache is small and approximate. Minimal output intentionally omits source locations and typed diagnostics. Platform-specific message paths must remain async/simple enough for sanitizer failure contexts.

## Test and Build Signals

Runtime signals include one-line minimal reports, caller-PC suppression of duplicate reports unless preserve mode is used, fatal handlers aborting, and Android abort messages containing the minimal report.
