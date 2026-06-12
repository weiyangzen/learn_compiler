# Research: sources/llvm-project/lldb/source/Plugins/Process/MacOSX-Kernel/ProcessKDP.cpp

## Purpose
`ProcessKDP.cpp` implements LLDB's `kdp-remote` process plugin for Darwin kernel debugging. It handles plugin registration, remote connection setup, process state transitions, memory and breakpoint operations, async stop detection, dynamic-loader selection, and a KDP packet command.

## Important APIs/data structures
Key elements are `ProcessKDP`, `PluginProperties`, global `packet-timeout` settings, `g_kernel_tid`, `CommunicationKDP m_comm`, `m_async_broadcaster`, `m_async_thread`, `m_dyld_plugin_name`, `m_kernel_load_addr`, and the nested command objects for `process plugin packet send`.

## Control flow
`Initialize` registers the process plugin and KDP log channel. `CanDebug` accepts Apple Darwin/MacOS/iOS/tvOS/watchOS/xrOS kernel executables. `DoConnectRemote` disables JIT, opens a connection, reattaches/connects via KDP, merges host architecture into the target, extracts kernel UUID/load address, selects EFI/no loader or Darwin kernel loader, creates the synthetic kernel thread, and marks the process stopped. Resume starts an async thread, configures hardware single-step when needed, sends resume, and marks running. The async thread waits for KDP exception packets and converts them to thread stop info.

## Dependencies
The file depends on `CommunicationKDP`, `ThreadKDP`, `ProcessKDPLog`, LLDB plugin manager, target/module/symbol APIs, connection file descriptors, dynamic loader plugins, command interpreter APIs, and generated `ProcessKDPProperties.inc` files.

## Integration points
This is the main integration point between LLDB's `Process` abstraction and the KDP transport. It feeds `DynamicLoaderDarwinKernel`, exposes memory IO through `DoReadMemory`/`DoWriteMemory`, delegates register access through `ThreadKDP`, and exposes a manual packet-sending command.

## Risks
Launch, PID/name attach, memory allocation, deallocation, and signals are intentionally unsupported. KDP cannot interrupt a running kernel, so halt/detach behavior is constrained. Async state depends on exception packets arriving. Symbol lookup for EFI UUIDs has several optional fallback paths that can silently fail.

## Test/build signals
Build signals include generated properties, Darwin-only plugin linking, and command object compilation. Functional signals include connect failure paths, architecture merge, EFI vs Darwin-kernel detection, resume/exception stop transitions, breakpoint set/remove, chunked 512-byte reads, and packet command validation.
