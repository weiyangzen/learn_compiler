# Research: sources/llvm-project/compiler-rt/lib/xray/xray_basic_logging.cpp

## Purpose

`xray_basic_logging.cpp` implements XRay's basic in-memory logging mode and file flushing path.

## Important APIs and Data Structures

Key APIs are `basicLoggingInit()`, `basicLoggingFinalize()`, `basicLoggingFlush()`, `basicLoggingReset()`, `basicLoggingHandleArg0RealTSC()`, `basicLoggingHandleArg0EmulateTSC()`, `basicLoggingHandleArg1RealTSC()`, `basicLoggingHandleArg1EmulateTSC()`, and `basicLogDynamicInitializer()`. Important structures include `StackEntry`, `ThreadLocalData`, and `BasicLoggingOptions`.

## Control Flow

Initialization parses options, opens a global log, sets handler pointers, and prepares pthread TLS destruction. Per-event handlers use a recursion guard, read TSC/CPU, maintain a shadow stack for duration filtering, append records to a thread-local buffer, and flush full buffers to the log under a mutex. Finalize/flush/reset coordinate log lifecycle.

## Dependencies

It depends on sanitizer internal allocation/libc, pthreads, file APIs, XRay records, recursion guards, basic/global flags, TSC utilities, log writer, and interface-internal handler installation.

## Integration Points

The XRay log interface selects this mode for naive/basic logging, and architecture trampolines call the installed arg0/arg1 handlers at instrumented function boundaries.

## Risks

Logging code must be never-instrumented enough to avoid recursion. TLS buffer lifetime, pthread destructors, threshold rewinding, and TSC frequency handling are concurrency-sensitive. Bad buffer sizing can drop or corrupt records.

## Test and Build Signals

Runtime signals include basic mode initialization success, valid naive log headers, records containing pid/tid/cpu/tsc/function id, threshold filtering of short calls, flush/finalize status, and no recursion during logging.
