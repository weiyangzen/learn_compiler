# Research: sources/llvm-project/compiler-rt/lib/hwasan/hwasan_report.h

## Purpose
This private header declares HWASan reporting entry points used by the runtime, allocator, signal handlers, and mismatch dispatch code.

## Important APIs/Data Structures
The declarations are `ReportStats`, `ReportTagMismatch`, `ReportInvalidFree`, `ReportTailOverwritten`, `ReportRegisters`, and `ReportAtExitStatistics`. They use sanitizer `StackTrace`, `uptr`, and `u8` types.

## Control Flow
The header has no direct control flow. Callers invoke report functions when an error condition is detected or when at-exit/statistics output is requested.

## Dependencies
It includes sanitizer internal definitions and stacktrace declarations. Implementations live mostly in `hwasan_report.cpp`; some declared functions may be no-op or unimplemented in this subset.

## Integration Points
Allocator code reports invalid free and tail overwrite through this header. Access-check mismatch handling and platform signal handlers report tag mismatches and registers through it.

## Risks
Reporting functions can terminate the process depending on fatality and flags. Declarations must stay synchronized with the implementation and external callers.

## Test/Build Signals
Build success validates signatures. Error-report tests validate that these entry points produce expected diagnostics and summaries.
