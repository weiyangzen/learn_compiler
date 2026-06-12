# Research: sources/llvm-project/compiler-rt/lib/ubsan/ubsan_diag.h

## Purpose

`ubsan_diag.h` defines the diagnostic surface used by the full UBSan runtime. It gives handlers a uniform way to describe source, memory, and symbolized locations; attach notes/ranges; format typed values; and coordinate report emission.

## Important APIs and Data Structures

Important types are `Location`, `Range`, `TypeName`, `ErrorType`, `Diag`, `ReportOptions`, and `ScopedReport`. Key APIs include `getSymbolizedLocation()`, `getCallerLocation()`, `ignoreReport()`, `Diag::operator<<`, and the `GET_REPORT_OPTIONS` macro that captures caller PC/BP for stack reporting.

## Control Flow

A handler acquires a `SourceLocation`, derives an `ErrorType`, consults `ignoreReport()`, constructs a `ScopedReport`, then creates one or more temporary `Diag` objects. `Diag` accumulates up to eight arguments and one range, and its destructor emits the final text.

## Dependencies

The header depends on `ubsan_value.h`, sanitizer stacktrace/symbolizer APIs, sanitizer integer aliases, and `ubsan_checks.inc` for the `ErrorType` enum.

## Integration Points

It is the common contract between UBSan handlers, standalone diagnostics, monitor hooks, suppressions, symbolization, and sanitizer report locking.

## Risks

`Location` may hold non-owned symbolized stacks, so lifetimes matter. `SourceLocation::acquire()` based deduplication changes state. `Diag` has fixed argument/range limits and emits from a destructor, making control-flow and temporary lifetime significant.

## Test and Build Signals

Build signals are successful inclusion by UBSan handlers and diagnostics code. Runtime signals include non-interleaved reports, symbolized caller fallback for invalid locations, correct `%0` substitution, stack traces when requested, and suppression/deduplication behavior.
