# Research: sources/gcc/libsanitizer/sanitizer_common/sanitizer_unwind_linux_libcdep.cpp

## Purpose
Provides unwind.h-based slow stack unwinding for Linux-like libc-dependent targets, including a separate path for signal-context unwinding when platform hooks are available.

## Important APIs/Data Structures
- `backtrace_frame_t`: frame record used by the Android/libcorkscrew-style signal unwinder.
- External hooks: `acquire_my_map_info_list`, `release_my_map_info_list`, `unwind_backtrace_signal_arch`.
- `Unwind_GetIP(...)`: architecture-aware IP extraction.
- `Unwind_Trace(...)`: `_Unwind_Backtrace` callback.
- `BufferedStackTrace::UnwindSlow(...)` overloads.

## Control Flow
The normal `UnwindSlow` path calls `_Unwind_Backtrace`, records PCs until depth or stop conditions are hit, then pops internal frames so the caller-supplied `pc` becomes frame zero. The context-based overload first checks whether a signal unwinder hook exists; if not, it falls back to the normal unwind. When hooks are present, it acquires map info, fills an `InternalMmapVector<backtrace_frame_t>`, releases map info, and translates returned PCs into the sanitizer trace buffer.

## Dependencies
Depends on target gating for Linux/Android/FreeBSD/NetBSD/Solaris/Haiku, `<unwind.h>`, sanitizer stacktrace helpers, and optional Android-specific hook symbols.

## Integration Points
Feeds sanitizer error reporting and stack collection on Unix-like platforms. The signal-context path integrates with external unwinder support supplied by the surrounding runtime or platform libraries.

## Risks
Architecture-specific IP extraction and stop codes are easy to get wrong, especially on ARM and NetBSD. The signal-unwind path depends on external hook initialization and assumes the returned PCs need a `+2` adjustment for certain unwinder implementations, which is a fragile ABI detail.

## Test/Build Signals
Compilation is platform-gated and architecture-conditional. Stack trace correctness tests, especially signal-handler unwinding tests on Android/ARM-class targets, are the strongest behavioral signals.
