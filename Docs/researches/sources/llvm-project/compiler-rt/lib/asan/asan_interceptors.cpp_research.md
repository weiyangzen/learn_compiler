# Research: sources/llvm-project/compiler-rt/lib/asan/asan_interceptors.cpp

## Purpose
This file defines ASan libc, pthread, string, context, exception, mmap, and syscall interception behavior for non-Fuchsia platforms.

## Important APIs/Data Structures
It uses sanitizer interception macros, `AsanInterceptorContext`, common interceptor hooks, `mmap_interceptor`, `munmap_interceptor`, `asan_thread_start`, and many `INTERCEPTOR` definitions for strings, numeric parsers, thread APIs, `longjmp`, C++ exception unwinding, `atexit`, and `vfork`.

## Control Flow
Interceptors initialize ASan if needed, validate memory ranges with ASan macros, then delegate to real functions. Thread creation wraps the user start routine with `asan_thread_start`, creates an `AsanThread`, tracks detached/join state, and restores signal masks. No-return interceptors call `__asan_handle_no_return`. Initialization registers platform, common, signal, string, jump, exception, thread, and vfork interceptors.

## Dependencies
It depends on allocator, mapping, poisoning, report, stack, stats, suppressions, thread state, LSan, sanitizer libc, errno, common interceptors, signal interceptors, and syscall interceptor includes.

## Integration Points
This is the main bridge between uninstrumented libc behavior and ASan diagnostics. It calls `StopInitOrderChecking` for thread-hostile or dlopen-hostile paths and cooperates with LSan around thread and strerror allocations.

## Risks
Interception availability is highly platform-dependent. Early calls before ASan initialization must avoid recursive allocator or string use. Range checks can be suppressed by interceptor or stack suppressions.

## Test/Build Signals
Signals include libc string overlap tests, pthread lifecycle tests, mmap shadow tests, longjmp/exception stack cleanup tests, and platform-specific interceptor registration logs.
