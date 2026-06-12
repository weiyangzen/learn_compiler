# Research: sources/llvm-project/libc/src/stdio/asprintf.cpp

## Purpose
This file implements `asprintf`, the allocated-string printf entrypoint that formats a varargs list into a heap-allocated buffer and returns the number of characters written.

## Important APIs/Data Structures
- Exports `LLVM_LIBC_FUNCTION(int, asprintf, (char **buffer, const char *format, ...))`.
- Wraps `va_list` in `internal::ArgList` so printf internals can copy and traverse arguments safely.
- Calls `printf_core::vasprintf_internalwith `<true>` under `LIBC_COPT_PRINTF_MODULAR`, otherwise without the template argument`.
- Maps printf internal errors through `printf_core::internal_error_to_errno` and writes `libc_errno`.

## Control Flow
The function starts a varargs list, captures it in `ArgList`, ends the raw `va_list`, and delegates formatting/allocation to `vasprintf_internal`. If the result is an error it returns `-1`; if the formatted length exceeds `int` it reports overflow; otherwise it casts the `size_t` count to `int` and returns it.

## Dependencies
It depends on `asprintf.h`, `arg_list`, `libc_errno`, `CPP/limits`, `printf_core/core_structs.h`, `error_mapper.h`, and `vasprintf_internal.h`.

## Integration Points
The implementation is selected by the top-level stdio CMake file. The modular variant supports modular printf dispatch, while the normal entrypoint can optionally emit the relocation marker for float module linkage.

## Risks
Varargs lifetime and copying must remain correct because formatting occurs after `va_end` on the raw list. Overflow handling is required because the public API returns `int` while the core returns `size_t`. Allocation failures and internal conversion errors must preserve errno semantics.

## Test/Build Signals
Tests should cover successful allocation, formatting with multiple argument kinds, allocation or conversion failure paths, and output lengths larger than `INT_MAX` where practical via mocks. Build coverage should include modular and non-modular printf configurations.
