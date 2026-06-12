# Research: sources/llvm-project/compiler-rt/lib/ubsan/ubsan_diag_standalone.cpp

## Purpose

`ubsan_diag_standalone.cpp` supplies standalone UBSan stack unwinding and the exported stack-printing helper used when UBSan is not embedded in another sanitizer runtime.

## Important APIs and Data Structures

It defines `BufferedStackTrace::UnwindImpl()` for the standalone configuration and exports `__sanitizer_print_stack_trace()`.

## Control Flow

When stack printing is requested, `__sanitizer_print_stack_trace()` captures the caller PC/BP, unwinds through `BufferedStackTrace::Unwind()`, and prints the resulting stack. The local `UnwindImpl()` delegates to `UnwindFast()` with context, max depth, PC, BP, stack top, and bottom.

## Dependencies

It depends on `ubsan_diag.h`, sanitizer stacktrace facilities, `GET_CALLER_PC_BP`, and standalone runtime initialization of sanitizer common state.

## Integration Points

The file connects UBSan diagnostics to the sanitizer-common stacktrace implementation and exposes a symbol compatible with other sanitizer tooling.

## Risks

Fast unwinding depends on frame-pointer availability and valid stack bounds. Caller PC adjustment must avoid reporting the helper itself as the top frame.

## Test and Build Signals

Build signals are standalone UBSan runtime linkage. Runtime signals include `print_stacktrace=1` reports and explicit `__sanitizer_print_stack_trace()` calls producing plausible frames without crashes.
