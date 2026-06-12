# Research: sources/llvm-project/lldb/source/Plugins/Process/MacOSX-Kernel/ProcessKDP.h

## Purpose
`ProcessKDP.h` declares the LLDB `Process` subclass for KDP remote Darwin kernel debugging. It defines the plugin's public lifecycle, process-control, memory, breakpoint, and async-thread interfaces.

## Important APIs/data structures
Important APIs include `CreateInstance`, `Initialize`, `DebuggerInitialize`, `Terminate`, `CanDebug`, `DoConnectRemote`, `DoResume`, `DoDetach`, `DoReadMemory`, `DoWriteMemory`, `EnableBreakpointSite`, `DisableBreakpointSite`, and `GetCommunication`. Key state includes `CommunicationKDP m_comm`, async broadcaster/thread, dynamic loader plugin name, kernel load address, command object, and weak kernel thread pointer.

## Control flow
The declarations mirror LLDB's `Process` virtual interface. Public overrides handle creation, attach/launch rejection, remote connect, state refresh, dynamic loader lookup, memory, and breakpoints. Protected helpers identify running/stepping/exited states, update the synthetic thread list, manage the async listener thread, and expose the single KDP kernel thread.

## Dependencies
The header depends on LLDB `Process`, `Thread`, `HostThread`, `Broadcaster`, `ArchSpec`, status/string utilities, and `CommunicationKDP`. It forward-declares `ThreadKDP`.

## Integration points
`ThreadKDP` is a friend and uses the process to access KDP communication. LLDB plugin registration constructs this process class, and the dynamic loader layer asks it for image-info/load-address state.

## Risks
The plugin models KDP as a single kernel thread, so consumers expecting ordinary process/thread control must respect KDP limitations. Friend access couples `ThreadKDP` and `CommunicationKDP` tightly to process internals.

## Test/build signals
Build coverage validates virtual override signatures against LLDB `Process`. Integration tests should cover process-plugin selection, command-object creation, async thread start/stop, and unsupported operation errors.
