# Research: sources/llvm-project/compiler-rt/lib/builtins/eprintf.c

## Purpose
Implements legacy `__eprintf`, the assertion failure reporting hook expected by some GCC-compatible runtimes.

## Important APIs/Data Structures
Exports `__eprintf` with file, line, expression, and function text arguments. It writes a diagnostic to standard error using `fprintf` and then calls `abort`.

## Control Flow
There is a single path: format the assertion failure message and terminate the process. The function does not return.

## Dependencies
Depends on `int_lib.h` and `stdio.h`; abort availability is pulled through runtime headers used by compiler-rt.

## Integration Points
Integrated with code or libraries that still lower failed assertions to `__eprintf` rather than directly calling modern libc assertion handlers.

## Risks
Formatting must remain ABI-compatible with callers that pass nullable function names. Because it aborts, tests should isolate it in subprocesses.

## Test/Build Signals
Build signal is the exported symbol. Runtime tests should invoke it in a child process and verify nonzero termination plus a diagnostic containing file, line, and expression.
