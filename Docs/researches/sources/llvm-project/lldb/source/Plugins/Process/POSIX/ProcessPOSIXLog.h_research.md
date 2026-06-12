# Research: sources/llvm-project/lldb/source/Plugins/Process/POSIX/ProcessPOSIXLog.h

## Purpose
`ProcessPOSIXLog.h` declares typed logging categories for shared POSIX process plugin code.

## Important APIs/data structures
`enum class POSIXLog : Log::MaskType` defines categories for breakpoints, memory, process, ptrace, registers, thread, watchpoints, and trace. `ProcessPOSIXLog` declares static `Initialize` and `Terminate`, and the header declares `LogChannelFor<POSIXLog>()`.

## Control flow
After channel registration, POSIX process code can use typed `GetLog(POSIXLog::...)` calls. LLVM bitmask enum support enables category masks.

## Dependencies
The header depends on LLDB `Log` and LLVM bitmask enum support.

## Integration points
Used by `NativeProcessNetBSD`, Linux single-step checking, `NativeProcessELF`, and other POSIX platform process code for consistent logging.

## Risks
The enum and implementation category array must stay synchronized. The channel lifecycle is global, so duplicate registration/unregistration ordering matters across plugin initialization.

## Test/build signals
Build signals verify bitmask enum support and channel specialization declaration. Runtime signals include category-specific log enabling.
