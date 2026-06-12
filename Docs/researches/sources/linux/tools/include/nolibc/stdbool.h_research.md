# Research: sources/linux/tools/include/nolibc/stdbool.h

## Purpose

`stdbool.h` provides the standard boolean aliases for nolibc builds.

## Important APIs and Data Structures

The important macros are `bool`, `true`, `false`, and `__bool_true_false_are_defined`.

## Control Flow

There is no runtime behavior; this is a compile-time compatibility header.

## Dependencies

The header is self-contained and relies on the C `_Bool` type.

## Integration Points

It is included by `nolibc.h` and supports code that uses standard boolean spelling without a host libc header.

## Risks

The macro form follows classic C `<stdbool.h>` behavior; C++ or unusual compiler modes may already define boolean names differently.

## Test and Build Signals

Signals include direct inclusion tests and compiling C code that uses `bool`, `true`, and `false` in nolibc mode.
