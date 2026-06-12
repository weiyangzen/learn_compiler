# Research: sources/linux/tools/include/nolibc/stdarg.h

## Purpose

`stdarg.h` provides nolibc's variadic argument support by mapping to compiler builtins.

## Important APIs and Data Structures

The important definitions are `va_list`, `va_start`, `va_end`, `va_arg`, and `va_copy`.

## Control Flow

There is no custom runtime flow. Variadic functions expand these macros into compiler-provided argument-list operations.

## Dependencies

The header depends only on compiler support for `__builtin_va_list` and related builtins.

## Integration Points

`stdio.h`, `err.h`, `getopt.h` diagnostics, and variadic syscall wrappers rely on this header.

## Risks

Correctness is delegated to the compiler ABI implementation. This is appropriate for freestanding builds but assumes the compiler target matches the runtime architecture.

## Test and Build Signals

Signals include printf-family formatting tests, variadic `open()` and `openat()` builds, and compilation with GCC and Clang on supported targets.
