# Research: sources/llvm-project/lldb/source/Plugins/Process/MacOSX-Kernel/ProcessKDPLog.cpp

## Purpose
`ProcessKDPLog.cpp` defines and registers the `kdp-remote` log channel categories used by the MacOSX-Kernel process plugin.

## Important APIs/data structures
The file defines a static `Log::Category g_categories[]`, static `Log::Channel g_channel`, a `LogChannelFor<KDPLog>()` specialization, and `ProcessKDPLog::Initialize`/`Terminate`.

## Control flow
Initialization registers the channel name `kdp-remote` with LLDB logging. Termination unregisters it. The channel's default mask is `KDPLog::Packets`, while categories expose async, breakpoints, communication, memory data, packets, process, step, thread, and watchpoint logging.

## Dependencies
It depends on `ProcessKDPLog.h` and LLDB's `Log` channel infrastructure.

## Integration points
`ProcessKDP::Initialize` and `Terminate` call this file's registration functions. KDP communication, process, and thread code retrieve loggers through `GetLog(KDPLog::...)`.

## Risks
Category names and enum values must stay aligned with `ProcessKDPLog.h`. Misregistration would make diagnostics unavailable or misleading during remote debugging.

## Test/build signals
Build signals include successful template specialization linkage. Runtime signals include `log enable kdp-remote packets` and related category names producing KDP diagnostics.
