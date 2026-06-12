# Research: sources/llvm-project/lldb/source/Plugins/Process/gdb-remote/GDBRemoteCommunicationClient.h

## Purpose

`GDBRemoteCommunicationClient.h` declares LLDB's high-level client-side facade for the GDB remote protocol. The class extends `GDBRemoteClientBase` with capability discovery, process launch/attach utilities, file and platform operations, register and memory access helpers, trace packets, structured-data configuration, and feature caches used by `ProcessGDBRemote`. It is the contract that converts debugger-side requests into typed packet helpers while remembering which optional remote features have already been queried.

The file is a declaration-only map of the client packet surface. It does not implement packet formatting here, but the method names and cached members show the supported protocol families and the expected ownership boundaries between the process plugin, platform operations, and lower packet transport.

## Important APIs and Data Structures

- `QOffsets` models a `qOffsets` reply. `segments` distinguishes segment-vs-section relocation semantics, and `offsets` stores one or more relocation values. Equality and stream output are declared for testing/logging.
- `PidTid` is a simple return carrier for packets that identify both a process and a thread.
- `GDBRemoteCommunicationClient` is the central API. Major method groups include handshake and capability discovery, launch configuration, memory, stop replies, thread selection, remote file I/O, register access, module lookup, trace control, memory tags, and process killing.
- Capability caches use `LazyBool` extensively, for example `m_supports_not_sending_acks`, `m_supports_thread_suffix`, `m_supports_vCont_*`, `m_supports_qXfer_*`, `m_supports_memory_tagging`, and `m_supports_qSaveCore`.
- Bitfield booleans capture features whose protocol state is simpler than a `LazyBool`, such as `m_supports_qProcessInfoPID`, `m_supports_z0` through `m_supports_z4`, `m_supports_qSymbol`, `m_supports_jThreadsInfo`, `m_supports_jModulesInfo`, and `m_supports_vRun`.
- Current protocol selection state is kept as separate process/thread IDs for general packets and run-control packets: `m_curr_pid`, `m_curr_pid_run`, `m_curr_tid`, and `m_curr_tid_run`.
- Host and target metadata caches include `m_host_arch`, `m_process_arch`, OS versions, host name, default packet timeout, page size, max packet size, `m_qSupported_response`, addressable-bit fields, process standalone binary data, and the parsed qXfer memory map.

## Control flow

The client is intended to begin with `HandshakeWithServer`, then negotiate core behavior through packets such as `QueryNoAckModeSupported`, `GetRemoteQSupported`, `GetHostInfo`, and assorted `Get*Supported` methods. Most support methods are lazy: a public query checks a cache, sends the relevant packet when the state is still `eLazyBoolCalculate`, and records the result for later calls.

Launch flow is represented by packet helpers that accumulate launch state on the remote server: environment packets, launch architecture, event data, stdin/stdout/stderr file paths, working directory, ASLR and detach-on-error flags, followed by `LaunchProcess` or `vRun`-style support. Runtime control then uses current-thread selection (`SetCurrentThread`, `SetCurrentThreadForRun`, `SendSetCurrentThreadPacket`) and run-control capability checks (`GetVContSupported`, reverse continue/step support).

For memory and registers, the class exposes typed entry points that hide packet details: memory allocation/deallocation, memory-region lookup, `ReadRegister`, `ReadAllRegisters`, register writes, save/restore register state, sync thread state, and memory-tag read/write operations. File and platform methods wrap the `vFile` and platform packet families with LLDB `FileSpec`, `File::OpenOptions`, `Status`, and `GDBRemoteFStatData`.

Trace flow is explicit and JSON-oriented: `SendTraceSupported`, `SendTraceStart`, `SendTraceStop`, `SendTraceGetState`, and `SendTraceGetBinaryData` take or return typed trace request/response structures from `TraceGDBRemotePackets.h`.

## Dependencies

This header depends on the local GDB remote client base and LLDB utility types:

- `GDBRemoteClientBase.h` for transport and common client packet behavior.
- LLDB utility and host types such as `ArchSpec`, `AddressableBits`, `File`, `FileSpec`, `ProcessInfo`, `StructuredData`, `UUID`, `GDBRemote`, and trace packet structures.
- `ProcessGDBRemote` appears in declarations for process-specific packet decisions such as `AvoidGPackets`.
- LLVM support types include `VersionTuple`, `Expected`, `Error`, `MD5::MD5Result`, `StringRef`, `ArrayRef`, and JSON values.

The client API also reflects remote-server dependencies: if a server does not implement a packet, the corresponding support cache must converge to unsupported and callers must fall back.

## Integration points

- `ProcessGDBRemote` uses this class to drive remote debugging sessions, discover server support, set current thread context, read/write registers and memory, handle stop replies, and serve qSymbol lookups.
- LLDB platform code can use the file and process-list APIs to operate on a remote host through `vFile`, `qfProcessInfo`, shell, directory, symlink, unlink, permission, and MD5 packets.
- Server feature negotiation is integrated through `GetServerSupportedFeatures`, `GetSupportedStructuredDataPlugins`, and `ConfigureRemoteStructuredData`.
- Dynamic loader/module discovery uses `GetModuleInfo`, `GetModulesInfo`, `GetProcessStandaloneBinary`, `GetQOffsets`, and qXfer libraries/memory-map feature checks.
- Trace plugins integrate through the JSON trace packet methods, and memory-tagging targets integrate through `ReadMemoryTags` and `WriteMemoryTags`.

## Risks

- Capability cache invalidation is subtle. `ResetDiscoverableSettings(bool did_exec)` is needed because exec and reconnect paths can change process-specific support, register layout, memory map, and packet behavior.
- The class has many independent support flags. Adding a packet without resetting or initializing its cache consistently can create stale behavior or unnecessary packet traffic.
- Current thread and current process are split between general operations and run-control operations; mixing `m_curr_tid` with `m_curr_tid_run` can route register/memory packets to a different context than continue/step packets.
- Optional protocol variants, such as `xPacketState::Prefixed` vs `Bare`, qXfer object availability, multiprocess IDs, and memory-tag packet support, require careful fallback behavior.
- Public methods return a mix of `bool`, `int`, `Status`, `Expected`, `optional`, and raw sizes. Callers need to distinguish unsupported packets from transport failure and target-side errors.

## Test/Build Signals

- This header should build with the gdb-remote plugin and all users of `GDBRemoteCommunicationClient`; declaration changes are likely to surface as compile failures in `ProcessGDBRemote` and platform packet code.
- Useful behavioral tests are packet-level LLDB gdb-remote tests that exercise `qSupported`, thread suffixes, `vCont`, `qXfer`, register read/write, `vFile`, launch setup, memory tags, trace packets, and save-core support.
- Since the file is a header with many cached members, ABI/layout-sensitive builds and warnings about uninitialized bitfields are relevant build signals.
- Tests should cover server replies that are implemented, unimplemented, malformed, and timeout/error cases because most public methods encode feature probing and fallback decisions.
