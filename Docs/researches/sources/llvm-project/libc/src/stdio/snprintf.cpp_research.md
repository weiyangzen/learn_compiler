# Research: sources/llvm-project/libc/src/stdio/snprintf.cpp

## Purpose

`snprintf.cpp` implements the public `snprintf` entrypoint for formatting into a caller-provided character buffer.

## Important APIs/data structures

The main API is `LLVM_LIBC_FUNCTION(int, snprintf, ...)`. It uses `internal::ArgList`, `printf_core::DropOverflowBuffer`, `printf_core::Writer`, `printf_main()` or `printf_main_modular()`, `internal_error_to_errno()`, and integer overflow checks.

## Control flow

The function creates a `va_list` from variadic arguments and wraps it in `internal::ArgList`, builds a drop-overflow writer bounded by `buffsz - 1` with a terminating NUL when `buffsz > 0`, runs the printf core, null-terminates the buffer, maps internal errors to `libc_errno`, rejects return counts larger than `int`, and returns the formatted character count.

## Dependencies

Dependencies include the matching public header, limits, argument-list support, libc errno, printf core structs, error mapper, printf main, writer support, and standard varargs/size headers as needed.

## Integration points

It integrates public string printf APIs with the shared printf-core parser/converter pipeline.

## Risks

Risks include varargs lifetime/copy semantics, truncation versus return-count behavior, `buffsz == 0` null-buffer handling for bounded variants, unbounded overflow responsibility for unbounded variants, and modular/non-modular parity.

## Test/build signals

Build signals are successful `snprintf` target compilation. Test signals include truncation behavior, null termination, return count overflow, formatting errors, and float formatting in modular builds.
