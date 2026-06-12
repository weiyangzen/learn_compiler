# Research: sources/gcc/libsanitizer/sanitizer_common/sanitizer_allocator_report.cpp

## Purpose
Implements shared fatal allocator diagnostics for sanitizer runtimes. The file centralizes reporting for invalid allocation parameters, oversized requests, out-of-memory conditions, and RSS-limit failures so allocator frontends can emit consistent summaries and terminate through one path.

## Important APIs/Data Structures
- `ScopedAllocatorErrorReport`: RAII wrapper that acquires `ScopedErrorReportLock`, switches output decoration to the error style in the constructor, and on destruction restores default styling, prints the stack, emits allocator hints, and calls `ReportErrorSummary`.
- `ReportCallocOverflow`, `ReportReallocArrayOverflow`, `ReportPvallocOverflow`, `ReportInvalidAllocationAlignment`, `ReportInvalidAlignedAllocAlignment`, `ReportInvalidPosixMemalignAlignment`, `ReportAllocationSizeTooBig`, `ReportOutOfMemory`, `ReportRssLimitExceeded`: exported `NORETURN` helpers for allocator failure sites.
- `SanitizerCommonDecorator d`: supplies color/style escapes used around the message body.

## Control Flow
Each reporting entry point constructs a `ScopedAllocatorErrorReport` on the stack, emits a formatted `Report(...)` or `ERROR_OOM(...)` line, exits the reporting scope, then unconditionally calls `Die()`. The destructor-driven tail work is important: stack printing, summary emission, and allocator hints happen after the primary message but before process termination.

## Dependencies
- `sanitizer_allocator.h` for allocator-facing helpers such as `PrintHintAllocatorCannotReturnNull`.
- `sanitizer_common.h` for `Report`, `Die`, `GetPageSizeCached`, `ReportErrorSummary`, and reporting locks.
- `sanitizer_report_decorator.h` for ANSI/color decoration.
- `sanitizer_stacktrace.h` transitively through the paired header.

## Integration Points
Called by allocator implementations when parameter validation or address-space/resource checks fail. The summary tags like `calloc-overflow` and `out-of-memory` are stable integration surfaces for log consumers and tooling that parse sanitizer output.

## Risks
- The functions are intentionally fatal; any accidental call site turns a recoverable allocator error into process death.
- Destructor-based summary logic means the `StackTrace *` argument must remain valid for the lifetime of the scoped report.
- Message wording differs slightly by platform (`SANITIZER_POSIX` branch for `aligned_alloc`), so downstream tests should not overfit exact text across targets.

## Test/Build Signals
There are no self-tests in this file. Confidence comes from allocator regression tests that trigger overflow and alignment failures, plus successful compilation of runtimes that include this translation unit with `sanitizer_common` reporting infrastructure.
