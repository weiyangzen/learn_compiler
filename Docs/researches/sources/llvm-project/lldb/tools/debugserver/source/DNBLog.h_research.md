# Research: sources/llvm-project/lldb/tools/debugserver/source/DNBLog.h

## Purpose
`DNBLog.h` declares debugserver's C-facing logging interface and the public logging macros used throughout the debugserver sources. It centralizes severity/threading flags, callback registration, runtime verbosity/debug toggles, and compile-time elision behavior behind `DNBLOG_ENABLED`.

## Important APIs and Data Structures
- Log flags: `DNBLOG_FLAG_FATAL`, `DNBLOG_FLAG_ERROR`, `DNBLOG_FLAG_WARNING`, `DNBLOG_FLAG_DEBUG`, `DNBLOG_FLAG_VERBOSE`, and `DNBLOG_FLAG_THREADED`.
- Low-level varargs functions: `_DNBLog`, `_DNBLogDebug`, `_DNBLogThreaded`, `_DNBLogError`, `_DNBLogFatalError`, and related variants. They carry `printf` format attributes for compile-time format checking.
- Runtime configuration APIs: `DNBLogSetLogMask`, `DNBLogGetLogMask`, `DNBLogCheckLogBit`, `DNBLogEnabled`, `DNBLogEnabledForAny`, debug and verbose getters/setters.
- Callback APIs: `DNBLogSetLogCallback` and `DNBLogGetLogCallback`, using `DNBCallbackLog` from `DNBDefs.h`.
- Public macros wrap all logging calls and guard them with `DNBLogEnabled()` or `DNBLogEnabledForAny(mask)`.

## Control Flow
Callers use macros such as `DNBLogError(...)` or `DNBLogThreadedIf(mask, ...)`. When logging is enabled, the macro dispatches to the corresponding `_DNBLog...` function; when disabled at compile time, most macros collapse to no-ops. Conditional logging by mask goes through `DNBLogEnabledForAny(mask)` before formatting work is performed.

## Dependencies
The header depends on `DNBDefs.h` for callback and debugserver typedefs, plus `<cstdint>` and `<cstdio>`. The `extern "C"` block exposes the API with C linkage.

## Integration Points
This header is used by exception handling, register dumping, and other debugserver code paths that need uniform diagnostics. `MachException.cpp` uses `DNBLogCheckLogBit(LOG_EXCEPTIONS)` and threaded logging macros; `DNBRegisterInfo.cpp` uses `DNBLog` and `DNBLogError`.

## Risks
- The macros use GNU-style `##__VA_ARGS__`, so portability depends on compiler support.
- When `DNBLOG_ENABLED` is undefined, declarations and many runtime configuration APIs disappear or become stub macros, which can change build behavior significantly.
- The header only declares the implementation; runtime safety depends on the unseen implementation's callback locking and varargs handling.

## Test and Build Signals
Compile-time signals include `printf` attribute diagnostics for bad format strings and successful inclusion from C++ translation units. Runtime signals include log mask filtering, callback invocation, and absence of formatting side effects when a macro guard prevents logging.
