# Research: sources/llvm-project/libc/src/stdio/vsprintf_modular.cpp

## Purpose

`vsprintf_modular.cpp` implements the internal modular entrypoint `__vsprintf_modular` for formatting into a caller-provided character buffer.

## Important APIs/data structures

The main API is `LLVM_LIBC_FUNCTION(int, __vsprintf_modular, ...)`. It always calls `printf_core::printf_main_modular()` through a `DropOverflowBuffer` and `Writer`.

## Control flow

The function uses the supplied `va_list`, formats through the modular printf core using an effectively unbounded destination buffer and then appending a terminating NUL, writes the terminator, maps errors to `libc_errno`, checks for `int` return overflow, and returns the count.

## Dependencies

Dependencies mirror the non-modular wrapper: public header, limits, argument-list support, libc errno, printf core structs, error mapper, printf main, writer support, and varargs/size headers as needed.

## Integration points

It is used when printf conversions are separated into modules while retaining the same public buffer semantics.

## Risks

Risks are divergence from the non-modular wrapper, missing modular converter linkage, and the same truncation/null-termination edge cases as the public variant.

## Test/build signals

Build signals are successful modular `vsprintf` target compilation. Test signals compare `__vsprintf_modular` against `vsprintf` for integer, string, pointer, and float formats.
