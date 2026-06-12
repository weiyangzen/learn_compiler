# Research: sources/llvm-project/libc/src/stdio/vsprintf.cpp

## Purpose

`vsprintf.cpp` implements the public `vsprintf` entrypoint for formatting into a caller-provided character buffer.

## Important APIs/data structures

The main API is `LLVM_LIBC_FUNCTION(int, vsprintf, ...)`. It uses `internal::ArgList`, `printf_core::DropOverflowBuffer`, `printf_core::Writer`, `printf_main()` or `printf_main_modular()`, `internal_error_to_errno()`, and integer overflow checks.

## Control flow

The function uses the supplied `va_list`, builds a drop-overflow writer using an effectively unbounded destination buffer and then appending a terminating NUL, runs the printf core, null-terminates the buffer, maps internal errors to `libc_errno`, rejects return counts larger than `int`, and returns the formatted character count.

## Dependencies

Dependencies include the matching public header, limits, argument-list support, libc errno, printf core structs, error mapper, printf main, writer support, and standard varargs/size headers as needed.

## Integration points

It integrates public string printf APIs with the shared printf-core parser/converter pipeline.

## Risks

Risks include varargs lifetime/copy semantics, truncation versus return-count behavior, `buffsz == 0` null-buffer handling for bounded variants, unbounded overflow responsibility for unbounded variants, and modular/non-modular parity.

## Test/build signals

Build signals are successful `vsprintf` target compilation. Test signals include truncation behavior, null termination, return count overflow, formatting errors, and float formatting in modular builds.
