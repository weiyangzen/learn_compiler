# Research: sources/llvm-project/compiler-rt/lib/msan/msan_report.h

## Purpose
Declares MSan-private reporting APIs for warnings, statistics, memory range descriptions, and address-range UMR diagnostics.

## Important APIs/Data Structures
Declares `ReportUMR`, `ReportExpectedUMRNotFound`, `ReportStats`, `ReportAtExitStatistics`, `DescribeMemoryRange`, and `ReportUMRInsideAddressRange`. It uses sanitizer `StackTrace`, `u32`, and `uptr` types.

## Control Flow
No implementation flow is present. The function signatures show report paths either consume a stack trace plus optional origin or derive diagnostics from an address range and poisoned offset.

## Dependencies
Includes sanitizer internal definitions and stacktrace declarations.

## Integration Points
Used by core warning code, interceptors, allocator/platform statistics paths, and shadow-printing APIs.

## Risks
Callers must pass initialized stack traces when available and valid origin IDs only when origin tracking is enabled. The reporting implementation may unwind if a stack trace is empty.

## Test/Build Signals
Compile coverage comes from MSan runtime files. Runtime signal comes from tests matching warning, origin, and statistics output.
