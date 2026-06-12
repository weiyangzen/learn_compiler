# Research: sources/llvm-project/lldb/source/Plugins/Process/MacOSX-Kernel/ProcessKDPLog.h

## Purpose
`ProcessKDPLog.h` declares the logging category mask and registration class for the KDP remote process plugin.

## Important APIs/data structures
The central data structure is `enum class KDPLog : Log::MaskType`, with bitmask categories for async, breakpoints, communication, long/short memory data, memory, packets, process, step, thread, and watchpoints. `ProcessKDPLog` exposes static `Initialize` and `Terminate`, and the header declares `LogChannelFor<KDPLog>()`.

## Control flow
Consumers call `GetLog(KDPLog::Category)` after initialization. The bitmask enum support macro enables category combinations and typed log-channel lookup.

## Dependencies
The file depends on `lldb/Utility/Log.h` and LLVM bitmask enum support.

## Integration points
All KDP plugin source files use these categories for diagnostics. Registration is driven by `ProcessKDP.cpp`; implementation lives in `ProcessKDPLog.cpp`.

## Risks
Adding a category requires updating both this enum and the category array in the `.cpp`. The final `LLVM_MARK_AS_BITMASK_ENUM(Watchpoints)` bound must remain the highest usable mask.

## Test/build signals
Compile-time signals include bitmask operator availability and log-channel specialization linkage. Runtime signals are successful log enable/disable by category.
