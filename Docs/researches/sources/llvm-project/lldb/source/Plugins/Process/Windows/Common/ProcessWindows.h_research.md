# Research: sources/llvm-project/lldb/source/Plugins/Process/Windows/Common/ProcessWindows.h

## Purpose
Declares the public LLDB `ProcessWindows` process plugin class. The header defines the live Windows debugging contract that the implementation fulfills: plugin creation/registration, process control, memory access, dynamic loading, thread updates, debug event callbacks, watchpoints, and pseudo-console setup.

## Important APIs and Data Structures
`ProcessWindows` inherits from both `Process` and `ProcessDebugger`. Important overrides include `EnableBreakpointSite`, `DisableBreakpointSite`, `DoDetach`, `DoLaunch`, `DoAttachToProcessWithID`, `DoResume`, `DoDestroy`, `DoHalt`, `DidLaunch`, `DidAttach`, `RefreshStateAfterStop`, `CanDebug`, `DoUpdateThreadList`, `IsAlive`, memory operations, `GetDynamicLoader`, and `DoGetMemoryRegionInfo`. The nested `WatchpointInfo` stores slot id, address, size, and access modes. Private state stores active watchpoints, slot-to-break-id mappings, and a `PTY`.

## Control flow
The class is instantiated through `CreateInstance`, registered by `Initialize`, and unregistered by `Terminate`. Runtime control flows through LLDB's `Process` virtual interface, while asynchronous Windows debug events flow through the `ProcessDebugger` callback interface. Watchpoint enablement uses the class-level slot maps and delegates per-thread register changes to Windows register contexts.

## Dependencies
The header pulls in `PseudoConsole`, `Process`, `Status`, LLDB forward declarations, `DynamicLoaderWindowsDYLD`, and local `ProcessDebugger`. It forward-declares `HostProcess`.

## Integration points
This class is the join point between LLDB's generic `Process` API and the Windows debug loop. It integrates with `TargetThreadWindows`, `RegisterContextWindows`, `DynamicLoaderWindowsDYLD`, `LocalDebugDelegate`, and the pseudo-console stdio path.

## Risks
The inheritance from both `Process` and `ProcessDebugger` makes state ownership important: process lifecycle and debugger-session lifecycle must remain aligned. Watchpoint bookkeeping has a fixed slot count and must stay consistent with the underlying register context implementation. `SetPseudoConsoleHandle` overrides process stdio behavior and depends on a valid `m_pty`.

## Test/Build Signals
Compile checks should verify all overridden virtual signatures match the current LLDB `Process` and `ProcessDebugger` APIs. Tests should exercise both launch and attach creation paths, memory operations, dynamic loader access, and watchpoint slot accounting.
