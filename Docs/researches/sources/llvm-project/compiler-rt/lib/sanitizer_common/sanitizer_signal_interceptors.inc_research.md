# Research: sources/llvm-project/compiler-rt/lib/sanitizer_common/sanitizer_signal_interceptors.inc

## Purpose
Defines shared signal and sigaction interceptors for sanitizer runtimes that need to observe or adjust user-installed signal handlers.

## Important APIs/Data Structures
- `SIGNAL_INTERCEPTOR_SIGNAL_IMPL` implements `signal`-style wrapper behavior.
- Interceptor definitions cover `bsd_signal`, `signal`, and `sigaction` depending on platform macros.
- `real_sigaction` provides a direct call-through helper when interception is enabled.
- `InitializeSignalInterceptors` registers available interceptors.

## Control Flow
The signal interceptors call sanitizer hooks around handler installation, then delegate to the real libc signal APIs. Initialization expands platform-specific `INIT_*` macros to register functions through common interceptor infrastructure.

## Dependencies
Depends on common interceptor macros, `__sanitizer_sigaction`, platform `sigaction` symbol naming, and sanitizer signal handling hooks provided by including translation units.

## Integration Points
Included into sanitizer interceptor source files rather than compiled alone. It connects user signal-handler registration to sanitizer signal machinery and runtime crash reporting.

## Risks
Signal APIs are ABI-sensitive and platform symbol names differ, for example NetBSD `__sigaction14`. Incorrect wrapping can break user handlers or sanitizer fatal-signal handling. The `.inc` file depends on macro context from its includer.

## Test/Build Signals
These files are gated by `sanitizer_platform.h` feature macros and are normally exercised by compiler-rt sanitizer runtime builds plus platform-specific sanitizer tests rather than by a standalone target. Useful signals are successful compiler-rt builds for the relevant OS/architecture, sanitizer lit tests that print stack traces or module maps, and any tests that force symbolization, leak checking, or fork handling. Signal tests should install handlers through `signal`, `bsd_signal`, and `sigaction`, then verify sanitizer handlers and user handlers coexist.
