# Research: sources/llvm-project/compiler-rt/lib/sanitizer_common/sanitizer_allocator_report.cpp

## Purpose

This implementation centralizes fatal allocator error reporting for sanitizer runtimes. It formats consistent diagnostics for overflow, invalid alignment, allocation-size limits, out-of-memory, and RSS-limit failures.

## Important APIs/Data Structures

`ScopedAllocatorErrorReport` is an RAII helper that locks reporting, prints error color decoration, prints the stack, emits allocator hints, and records an error summary. Exported `NORETURN` functions include `ReportCallocOverflow`, `ReportReallocArrayOverflow`, `ReportPvallocOverflow`, `ReportInvalidAllocationAlignment`, `ReportInvalidAlignedAllocAlignment`, `ReportInvalidPosixMemalignAlignment`, `ReportAllocationSizeTooBig`, `ReportOutOfMemory`, and `ReportRssLimitExceeded`.

## Control Flow

Each report function creates a `ScopedAllocatorErrorReport`, writes a specific error message with `Report` or `ERROR_OOM`, leaves the scope to print stack and summary, then calls `Die`. The scoped object uses `ScopedErrorReportLock` to serialize output and `SanitizerCommonDecorator` to reset formatting after the message.

## Dependencies

The file includes `sanitizer_allocator.h`, `sanitizer_allocator_report.h`, `sanitizer_common.h`, and `sanitizer_report_decorator.h`. It depends on `StackTrace`, `SanitizerToolName`, `GetPageSizeCached`, `PrintHintAllocatorCannotReturnNull`, `ReportErrorSummary`, and `Die`.

## Integration Points

Allocator frontends and interceptors call these functions when parameter validation fails or allocator policy requires a fatal error. The emitted summaries integrate with sanitizer report parsers and user-facing error output.

## Risks

Report paths must avoid allocation recursion as much as possible, but stack printing and summary construction still rely on common reporting infrastructure. Formatting is part of user-facing sanitizer behavior, so message changes may affect tests and downstream tooling.

## Test/Build Signals

Relevant tests intentionally trigger invalid `calloc`, `reallocarray`, `pvalloc`, `aligned_alloc`, `posix_memalign`, excessive allocation, OOM, and RSS-limit paths and verify report text, stack output, and process termination.
