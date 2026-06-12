# Research: sources/llvm-project/libc/src/stdio/vasprintf_modular.cpp

## Purpose

`vasprintf_modular.cpp` implements the modular helper `__vasprintf_modular`, the allocating printf variant that always uses modular printf conversion.

## Important APIs/data structures

The main API is `LLVM_LIBC_FUNCTION(int, __vasprintf_modular, (char **, const char *, va_list))`. It uses `ArgList`, `vasprintf_internal<true>()`, `internal_error_to_errno()`, and overflow checks.

## Control flow

The function wraps the input `va_list`, formats through the modular resizing-buffer backend, maps errors to `libc_errno`, checks the result length against `int`, and returns the count.

## Dependencies

Dependencies include limits, argument-list support, libc errno, printf core structs, error mapper, `vasprintf_internal.h`, and `vasprintf.h`.

## Integration points

It is the modular counterpart to `vasprintf.cpp` and should preserve identical allocation and return semantics.

## Risks

Risks include divergence from public `vasprintf`, missing modular converter linkage, and allocation/overflow behavior after the internal helper returns.

## Test/build signals

Build signals are modular vasprintf target compilation. Test signals compare `__vasprintf_modular` with `vasprintf` across integer, string, pointer, and float formats.
