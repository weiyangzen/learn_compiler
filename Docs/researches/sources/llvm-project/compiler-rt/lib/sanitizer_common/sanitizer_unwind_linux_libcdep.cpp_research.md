# Research: sources/llvm-project/compiler-rt/lib/sanitizer_common/sanitizer_unwind_linux_libcdep.cpp

## Purpose
`sanitizer_unwind_linux_libcdep.cpp` implements libc-dependent slow stack unwinding for Linux, Android, NetBSD, FreeBSD, Solaris, and Haiku sanitizer runtimes.

## Important APIs/Data Structures
It defines `BufferedStackTrace::UnwindSlow()` overloads, `Unwind_GetIP()`, `Unwind_Trace()`, `UnwindTraceArg`, and optional Android libcorkscrew-style function pointers `acquire_my_map_info_list`, `release_my_map_info_list`, and `unwind_backtrace_signal_arch`.

## Control Flow
Normal slow unwind runs `_Unwind_Backtrace()`, records valid PCs, stops on max depth or invalid low-page addresses, adjusts frames so the supplied PC is first, and patches frame zero. Signal-context unwind uses Android-provided unwind hooks if present, otherwise falls back to regular slow unwind.

## Dependencies
The file is platform-gated for Unix-like targets and depends on `<unwind.h>`, optional Android `dlfcn.h`, sanitizer common helpers, stacktrace storage, page-size helpers, and architecture-specific ARM VRS access when needed.

## Integration Points
This is the main POSIX slow unwinder used by sanitizer reports when fast frame-pointer unwinding is unavailable or unsuitable.

## Risks
Unwinder behavior varies across libgcc, libunwind, and platform EH implementations. ARM instruction-set PC normalization and libcorkscrew `+2` compensation are architecture-specific. Signal-context support depends on external weak function pointers being available and correct.

## Test/Build Signals
Build signals include successful compilation on each gated OS and architecture. Runtime signals are stack traces with valid nonzero PCs, correct first-frame PC, bounded max depth, and graceful fallback when signal unwinder hooks are absent.
