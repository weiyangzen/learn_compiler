# Research: sources/llvm-project/lldb/tools/debugserver/source/DNBLog.cpp

## Purpose

`DNBLog.cpp` implements debugserver's logging backend when `DNBLOG_ENABLED` is defined. It manages debug/verbose flags, log masks, the log callback, and formatted threaded/error/warning/fatal logging helpers.

## Important APIs and Data Structures

- Global state includes `g_debug`, `g_verbose`, `g_log_bits`, `g_log_callback`, `g_log_baton`, and `g_message_id`.
- Configuration APIs include `DNBLogSetDebug`, `DNBLogSetVerbose`, `DNBLogSetLogMask`, `DNBLogGetLogMask`, `DNBLogSetLogCallback`, and `DNBLogEnabledForAny`.
- Internal emitters include `_DNBLogVAPrintf`, `_DNBLog`, `_DNBLogDebug`, `_DNBLogDebugVerbose`, `_DNBLogThreaded`, `_DNBLogThreadedIf`, `_DNBLogError`, `_DNBLogFatalError`, `_DNBLogVerbose`, `_DNBLogWarningVerbose`, and `_DNBLogWarning`.

## Control Flow

Without `DNBLOG_ENABLED`, only the static debug/verbose variables remain in this file. With logging enabled, setters update global flags and callbacks. Log calls check callback availability, debug/verbose flags, or mask bits, format messages using `va_list` or `vasprintf`, and send them to the callback. Threaded logs compute time deltas, fetch the current Mach thread port, prefix messages with sequence/time/process/thread data, deallocate the thread port, and free temporary strings. Fatal logging exits with the supplied error code after emitting.

## Dependencies

The implementation depends on `DNBLog.h`, C varargs/stdio allocation functions, Mach thread APIs, pthread/process IDs, time APIs, and C++ `std::recursive_mutex` for callback serialization.

## Integration Points

All DNB/debugserver components use these logging functions and macros for diagnostics. The remote layer supplies the callback and log mask, so logs can be routed to LLDB or another consumer.

## Risks

Most global logging state is not atomic; the callback path is serialized but configuration changes are not. Fatal logging exits only inside the enabled callback branch, so behavior depends on logging being active. `vasprintf` failures drop messages. Threaded timing state is shared across all threads and protected only indirectly by the callback mutex path.

## Test and Build Signals

Signals include log masks filtering categories correctly, debug and verbose flags gating output, threaded messages containing sequence IDs and pid/thread identifiers, warning/error/fatal flags reaching the callback, and builds behaving correctly with `DNBLOG_ENABLED` both defined and omitted.
