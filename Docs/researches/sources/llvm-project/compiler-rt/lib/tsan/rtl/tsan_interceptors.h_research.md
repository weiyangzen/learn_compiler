# Research: sources/llvm-project/compiler-rt/lib/tsan/rtl/tsan_interceptors.h

## Purpose
Declares common scaffolding and macros for TSan interceptors.

## Important APIs/Data Structures
Important APIs/macros are `ScopedInterceptor`, `TsanInterceptorContext`, `libignore`, `in_symbolizer`, `MustIgnoreInterceptor`, `SCOPED_TSAN_INTERCEPTOR`, common interceptor range macros, and FreeBSD/NetBSD alias macros.

## Control Flow
An interceptor creates a scoped object to enter TSan runtime state, checks the real function, optionally returns directly when interceptors must be ignored, and exposes context to sanitizer_common interceptors for memory range tracking.

## Dependencies
Depends on sanitizer stacktrace/mac platform support, TSan RTL, platform macros, and interception framework macros supplied elsewhere.

## Integration Points
Included by POSIX, libdispatch, external-access, and other TSan interceptor implementations to keep entry/ignore behavior consistent.

## Risks
Macros control function bodies and returns, so misuse can produce subtle control-flow errors. Platform alias handling must match libc symbol names.

## Test/Build Signals
Build signal is interceptor source compilation across supported OSes. Runtime signal is correct ignore behavior and no recursion during symbolizer/internal operations.
