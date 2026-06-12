# Research: sources/gcc/libgo/runtime/go-assert.h

## Purpose
This header defines the lightweight assertion interface used by libgo runtime C code.

## Important APIs/Data Structures
The important pieces are the `__go_assert_fail` declaration and the macro `__go_assert(e)` that expands to either a no-op or a call carrying `__FILE__` and `__LINE__`.

## Control Flow
At compile time the macro inserts a conditional expression. On false expressions it delegates to the fatal handler in `go-assert.c`.

## Dependencies
It depends on C preprocessor support, the companion implementation file, and runtime code using the macro instead of libc `assert` where split-stack behavior matters.

## Integration Points
The header is included by runtime C files such as reflection support that want internal assertions without widening their external dependencies.

## Risks
Because it is a macro, side-effecting expressions can still behave unexpectedly if callers misuse it. The design also assumes that terminating immediately is acceptable anywhere the macro appears.

## Test/Build Signals
Validation is mostly indirect: successful libgo/runtime build for supported targets plus runtime tests that exercise the exported symbol or startup path.
