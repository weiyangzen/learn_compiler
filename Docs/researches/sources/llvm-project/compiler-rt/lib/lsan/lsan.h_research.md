# Research: sources/llvm-project/compiler-rt/lib/lsan/lsan.h

## Purpose

`lsan.h` is the private header for standalone LeakSanitizer runtime code. It declares initialization hooks, platform hooks, stack-trace macros, and global initialization state.

## Important APIs and Data Structures

Key macros are `GET_STACK_TRACE`, `GET_STACK_TRACE_FATAL`, `GET_STACK_TRACE_MALLOC`, `GET_STACK_TRACE_THREAD`, and `ENSURE_LSAN_INITED`. Functions include `InitializeInterceptors`, `ReplaceSystemMalloc`, `LsanOnDeadlySignal`, `InstallAtExitCheckLeaks`, `InstallAtForkHandler`, and `__lsan_init`. Extern globals are `lsan_inited` and `lsan_init_is_running`.

## Control Flow

Runtime code uses `ENSURE_LSAN_INITED` before operations that need initialized global state. Stack-trace macros create a `BufferedStackTrace` and unwind from the current PC/frame with fast-unwind options selected from common flags.

## Dependencies

The header depends on `lsan_thread.h`, either POSIX or Fuchsia platform headers, sanitizer common flags, and sanitizer stacktrace support.

## Integration Points

Allocator and interceptor files include this header to trigger initialization and collect allocation stack traces. Platform files provide the declared hooks used by `lsan.cpp`.

## Risks

`ENSURE_LSAN_INITED` checks that initialization is not already running, so calling it from initialization paths can trip assertions. Stack-trace macro behavior depends on correct frame and fast-unwind settings.

## Test/Build Signals

Signals include successful inclusion across standalone LSan sources, correct platform-header selection, no recursive initialization checks, and meaningful stack traces for fatal, malloc, and thread contexts.
