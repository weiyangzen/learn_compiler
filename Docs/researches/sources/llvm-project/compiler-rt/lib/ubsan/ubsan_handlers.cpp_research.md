# Research: sources/llvm-project/compiler-rt/lib/ubsan/ubsan_handlers.cpp

## Purpose

`ubsan_handlers.cpp` implements the full UBSan C ABI entry points for non-C++-specific undefined-behavior checks and converts compiler-emitted metadata into diagnostics and termination policy.

## Important APIs and Data Structures

It implements handlers for type mismatch, alignment assumptions, arithmetic overflow, div/rem overflow, shifts, bounds, unreachable/missing-return, VLA bounds, float-cast overflow, invalid values, implicit conversions, invalid builtins, ObjC casts, nullability, pointer overflow, CFI failures, and function type mismatch. Internal helpers include `ignoreReport()`, `handle*Impl()` functions, CFI formatting helpers, and `TypeCheckKinds`.

## Control Flow

Each public handler captures `ReportOptions`, acquires the location, computes a specific `ErrorType`, checks suppressions/deduplication, creates `ScopedReport`, emits one or more `Diag` messages, and abort variants call `Die()` after reporting. Some paths use caller symbolization when metadata lacks a source location.

## Dependencies

It depends on UBSan diagnostics, flags, monitor hooks, value decoding, sanitizer common utilities, suppression checks, symbolization, and type metadata structures declared in `ubsan_handlers.h`.

## Integration Points

These symbols are the runtime targets of Clang UBSan instrumentation and are listed in `ubsan_interface.inc` for export control. They interact with initialization, flags, suppressions, monitor data, and stack reporting.

## Risks

Handler signatures are ABI-sensitive. Deduplication via `SourceLocation::acquire()` is concurrency-sensitive. Old `float_cast_overflow` metadata compatibility uses heuristics. Abort handlers must not return, and CFI/report filtering must avoid suppressing unrecoverable failures.

## Test and Build Signals

Build signals are successful compiler-rt UBSan linkage and exported symbols. Test/runtime signals include sanitizer lit tests for each check kind, correct recoverable versus abort behavior, suppression matching, `halt_on_error`, stack traces, and diagnostic text for edge cases such as null, misalignment, overflow, and CFI.
