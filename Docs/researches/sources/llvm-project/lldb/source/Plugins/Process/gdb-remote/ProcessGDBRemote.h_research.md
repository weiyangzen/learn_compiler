# Research: sources/llvm-project/lldb/source/Plugins/Process/gdb-remote/ProcessGDBRemote.h

## Purpose
Declares the `process_gdb_remote::ProcessGDBRemote` LLDB process plugin, the main bridge between LLDB's `Process` abstraction and a remote GDB/debugserver protocol endpoint. It covers launch, attach, connection management, resume/stop handling, memory/register/breakpoint/watchpoint operations, module discovery, tracing, fork/vfork/exec handling, and async packet processing.

## Important APIs/data structures
- `ProcessGDBRemote : Process, GDBRemoteClientBase::ContinueDelegate` is the central process implementation.
- Static plugin APIs: `CreateInstance`, `Initialize`, `DebuggerInitialize`, `Terminate`, `GetPluginNameStatic`, `GetPluginDescriptionStatic`.
- Lifecycle APIs include `DoLaunch`, `DoConnectRemote`, `DoAttachToProcessWithID`, `DidAttach`, `DidLaunch`, `DoDestroy`, `DidExit`, and `WillLaunchOrAttach`.
- Execution APIs include `WillResume`, `DoResume`, `DoHalt`, `DoDetach`, `DoSignal`, `RefreshStateAfterStop`, and continue-delegate callbacks such as `HandleStopReply`.
- Memory APIs include `DoReadMemory`, `ReadMemoryRanges`, `SendMultiMemReadPacket`, `ParseMultiMemReadPacket`, `DoWriteMemory`, allocation/deallocation, flash erase/done, and memory-tag read/write hooks.
- Protocol state is stored in `m_gdb_comm`, `m_last_stop_packet`, `m_register_info_sp`, async broadcaster/listener/thread fields, thread id/pc vectors, stop-info JSON objects, continue-tid collections, module-spec cache, and register flag/enum maps.

## Control flow
Plugin creation returns this process only for gdb-remote-compatible launch, attach, or connect scenarios. Launch and attach paths prepare the remote, establish or spawn debugserver communication, then call shared post-launch/attach setup that resolves architecture, registers, modules, signals, and thread state. Resume flow gathers per-thread resume intentions into `m_continue_*` vectors, sends protocol continue packets through `m_gdb_comm`, and later consumes stop replies through async callbacks. Stop processing updates cached stop packets, thread lists, expedited registers, queue information, dynamic-loader data, and per-thread `StopInfo`. Memory and breakpoint calls are translated into remote packets, with fallbacks for packet limitations.

## Dependencies
Depends heavily on LLDB target/process abstractions, `GDBRemoteCommunicationClient`, `GDBRemoteRegisterContext`, dynamic register information, structured data, module specs, loaded-module metadata, broadcaster/listener threading, and LLVM containers. It also grants friendship to `ThreadGDBRemote`, `GDBRemoteCommunicationClient`, and `GDBRemoteRegisterContext` so those components can coordinate process-private protocol state.

## Integration points
Registers as LLDB's `gdb-remote` process plugin and provides a plugin command object/history dump. It integrates with `ThreadGDBRemote` for thread construction and stop-info calculation, with dynamic loaders and module lists for remote shared-library discovery, with Unix signal models, with trace APIs, and with LLDB's breakpoint/watchpoint infrastructure. The properties table in `ProcessGDBRemoteProperties.td` controls packet timeout, target-definition files, SVR4 library usage, `g` packet behavior, and packet-test delay.

## Risks
The class centralizes many cross-cutting protocol behaviors, so stale state in cached stop packets, thread ids, dynamic registers, module caches, or async-thread coordination can cause subtle debugger misbehavior. Remote stub feature variation is a major risk: memory, breakpoint batching, register packets, tracing, and XML register discovery all need fallback paths. Threading fields and recursive mutexes indicate concurrency-sensitive state around async stop handling. Fork/vfork/exec and flash/memory-tag operations widen the compatibility surface.

## Test/build signals
This header is built through the gdb-remote process plugin and exercised by LLDB remote debugging tests covering launch/attach/connect, stop replies, thread lists, register contexts, memory transfer, breakpoints/watchpoints, fork events, module loading, and trace packet support. Header-only changes should be validated by building the gdb-remote plugin and by protocol-level LLDB tests against compatible stubs.
