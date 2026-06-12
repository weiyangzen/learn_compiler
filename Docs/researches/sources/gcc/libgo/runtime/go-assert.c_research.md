# Research: sources/gcc/libgo/runtime/go-assert.c

## Purpose
This file provides a libgo-specific assertion failure handler that avoids depending on the libc `assert` machinery in stack-splitting-sensitive runtime code.

## Important APIs/Data Structures
The central API is `__go_assert_fail(const char *file, unsigned int lineno)`, declared in `go-assert.h` and implemented using `runtime_printf` and `abort`.

## Control Flow
On failure it prints a formatted runtime message containing the file and line number, then unconditionally aborts the process. There is no recovery path.

## Dependencies
It depends on `runtime.h`, `go-assert.h`, and the runtime formatting function `runtime_printf`.

## Integration Points
This is paired with the `__go_assert` macro in `go-assert.h` and is used by runtime C code that wants assertions without forcing ordinary libc `assert` semantics or stack-split behavior.

## Risks
The implementation is intentionally fatal and currently lacks a stack trace, as the comment notes. That keeps it simple but reduces diagnostic depth during runtime failures.

## Test/Build Signals
Validation is mostly indirect: successful libgo/runtime build for supported targets plus runtime tests that exercise the exported symbol or startup path.
