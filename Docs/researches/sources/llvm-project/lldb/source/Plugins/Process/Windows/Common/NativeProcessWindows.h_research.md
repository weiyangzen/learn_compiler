# Research: sources/llvm-project/lldb/source/Plugins/Process/Windows/Common/NativeProcessWindows.h

## Purpose
`NativeProcessWindows.h` declares the Windows implementation of `NativeProcessProtocol` plus the native delegate adapter used by `DebuggerThread`.

## Important APIs/data structures
- `NativeProcessWindows` derives from both `NativeProcessProtocol` and `ProcessDebugger`.
- Nested `Manager` implements native launch and attach and advertises the `libraries` extension.
- Public overrides cover process control, memory, breakpoints, loaded libraries, auxv, architecture, and pending-library-event queries.
- `NativeDebugDelegate` implements `IDebugDelegate` by directly forwarding to a `NativeProcessWindows &`.
- Private state includes `ArchSpec m_arch`, `m_loaded_modules`, and `m_pending_library_events`.

## Control flow
The class is constructed only through private constructors used by `Manager::Launch` and `Manager::Attach`. Debugger callbacks arrive through `NativeDebugDelegate` and are handled by overrides inherited from `ProcessDebugger` plus Windows-native stop management.

## Dependencies
The header depends on LLDB's `NativeProcessProtocol`, `IDebugDelegate`, and `ProcessDebugger`. It forward-declares Windows native process/thread/delegate classes.

## Integration points
`NativeThreadWindows` instances live in the inherited native thread list. `ProcessDebugger` provides launch, attach, detach, kill, memory, and initial-stop machinery. `NativeDebugDelegate` is the glue between the common debug-event pump and the native protocol process object.

## Risks
Multiple inheritance means methods from `NativeProcessProtocol` and `ProcessDebugger` must stay semantically aligned. `NativeDebugDelegate` stores a reference, so it assumes the process outlives all delegate callbacks. The manager's extension set only declares libraries; adding native features requires explicit extension updates.

## Test/build signals
Compile-time signals include override compatibility with `NativeProcessProtocol` and `IDebugDelegate`. Runtime signals include correct native process creation by the manager, library list support, and correct event forwarding through `NativeDebugDelegate`.
