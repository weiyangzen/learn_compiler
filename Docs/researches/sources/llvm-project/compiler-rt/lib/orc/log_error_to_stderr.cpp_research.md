# Research: sources/llvm-project/compiler-rt/lib/orc/log_error_to_stderr.cpp

## Purpose

`log_error_to_stderr.cpp` provides a simple exported error logger for the ORC runtime. It prints runtime error messages to standard error with a fixed prefix.

## Important APIs and Data Structures

The single exported function is `__orc_rt_log_error_to_stderr(const char *ErrMsg)`.

## Control Flow

When called, the function emits `orc runtime error: <message>` followed by a newline using `fprintf(stderr, ...)`. It does no allocation, formatting beyond the prefix, or error recovery.

## Dependencies

The file depends on `compiler.h` for `ORC_RT_INTERFACE` and on C stdio.

## Integration Points

Executors or tests can use this function as the implementation or alias target for `__orc_rt_log_error` declared in `common.h`. Platform run-program paths call the logger when dynamic lookup or close operations fail.

## Risks

The function assumes `ErrMsg` is non-null. Stderr output is process-global and can interleave across threads. It reports errors but does not abort or propagate status.

## Test and Build Signals

Build signals are an exported C symbol with default visibility. Runtime signals are visible stderr diagnostics whenever ORC runtime code routes an error through this logger.
