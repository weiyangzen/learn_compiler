# Research: sources/llvm-project/libc/include/llvm-libc-macros/unistd-macros.h

## Purpose

`sources/llvm-project/libc/include/llvm-libc-macros/unistd-macros.h` provides platform-specific macro definitions for access, seek, syscall, and POSIX option constants.

## Important APIs and Data Structures

Important macros exported or controlled here include `STDIN_FILENO`, `STDOUT_FILENO`, `STDERR_FILENO`.

## Control Flow

The portable wrapper enters through its include guard and includes the Linux implementation only when `__linux__` is defined; other targets see an empty guarded header.

## Dependencies

Direct includes are `linux/unistd-macros.h`. Conditional compilation keys visible in the file include `__linux__`.

## Integration Points

HdrGen YAML specs and public headers include this file to expose standard/POSIX constants without duplicating values in every generated header. Platform subdirectories override or fill in the generic wrappers for the selected target OS.

## Risks

Macro values are ABI-visible and often must match compiler builtins, Linux UAPI values, POSIX constants, or UEFI calling conventions exactly. Function-like macros also risk double evaluation or type assumptions if changed casually.

## Test/Build Signals

Build signals are successful preprocessing on supported targets and absence of duplicate macro redefinition warnings. Test signals include compile-time assertions for representative values, public-header include tests, and platform matrix builds for conditional branches.
