# Research: sources/llvm-project/compiler-rt/lib/tsan/rtl/tsan_stack_trace.h

## Purpose
This header declares TSan's variable-size stack trace wrapper used when report reconstruction needs dynamically allocated PC arrays.

## Important APIs/data structures
`VarSizeStackTrace` extends `StackTrace` and owns `uptr *trace_buffer`. It exposes `Init`, `ResizeBuffer`, `ReverseOrder`, a constructor, and a destructor.

## Control flow
Callers construct an empty trace, initialize it from a PC array and optional top PC, optionally reverse order, and rely on the destructor to free the owned buffer. The public `StackTrace` base fields are kept pointed at `trace_buffer`.

## Dependencies
It includes sanitizer `sanitizer_stacktrace.h` and `tsan_defs.h`. Implementations rely on TSan allocation helpers from `tsan_mman.h`.

## Integration points
Used by `tsan_rtl_report.cpp` for current and restored access stacks and by `tsan_stack_test.cpp` for stack trace unit coverage.

## Risks
Ownership is manual and non-copy-safe unless callers respect the class's simple lifetime model. The base `StackTrace::trace` pointer must remain synchronized with `trace_buffer`.

## Test/build signals
Stack unit tests cover basic initialization and trimming through both variable-size and buffered stack trace types.
