# Research: sources/linux/include/linux/stdarg.h

## Purpose
This header provides kernel-local variadic argument definitions using compiler builtins.

## Important APIs/Data Structures
It defines `va_list`, `va_start()`, `va_end()`, `va_arg()`, and `va_copy()` as wrappers around `__builtin_va_*`.

## Control Flow
There is no runtime control flow beyond compiler-generated variadic argument handling at call sites.

## Dependencies
It depends on compiler support for builtin varargs and intentionally avoids a libc dependency.

## Integration Points
Kernel formatting, logging, tracing, and any variadic kernel API include this header for portable vararg handling inside the kernel build.

## Risks
Risks include ABI/compiler mismatch for variadic calls, forgetting `va_end()`, reusing a `va_list` without `va_copy()`, and assuming userspace libc definitions are available.

## Test/Build Signals
Signals include successful builds with supported compilers and runtime tests of printk/vsprintf-style variadic formatting paths.
