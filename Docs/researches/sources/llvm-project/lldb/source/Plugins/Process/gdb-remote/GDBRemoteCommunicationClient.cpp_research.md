# Research: sources/llvm-project/lldb/source/Plugins/Process/gdb-remote/GDBRemoteCommunicationClient.cpp

## Purpose

`GDBRemoteCommunicationClient.cpp` implements LLDB's high-level client for the gdb-remote protocol. It builds on `GDBRemoteClientBase` to negotiate remote capabilities, launch and attach processes, query host/process/thread state, manipulate memory/registers/breakpoints/files, handle platform commands, query modules and extended XML features, configure structured data, and drive tracing packets.

## Important APIs/data structures

- Constructor/destructor and `ResetDiscoverableSettings`: initialize and reset many lazy capability flags and cached host/process metadata.
- Handshake/capability APIs: `HandshakeWithServer`, `QueryNoAckModeSupported`, `GetRemoteQSupported`, `GetVContSupported`, `GetThreadSuffixSupported`, `MaybeEnableCompression`, and feature getters.
- Process/host APIs: `GetHostInfo`, `GetCurrentProcessInfo`, `GetProcessInfo`, `GetCurrentProcessID`, `LaunchProcess`, `Detach`, `KillProcess`, `FindProcesses`, `LaunchGDBServer`, and `QueryGDBServer`.
- Thread APIs: `SetCurrentThread`, `SetCurrentThreadForRun`, `GetStopReply`, `GetThreadStopInfo`, `GetCurrentProcessAndThreadIDs`, `GetCurrentThreadIDs`, and `SyncThreadState`.
- Memory/breakpoint APIs: `AllocateMemory`, `DeallocateMemory`, `GetMemoryRegionInfo`, `ReadMemoryTags`, `WriteMemoryTags`, `SendGDBStoppointTypePacket`, and watchpoint support queries.
- File/platform APIs: `RunShellCommand`, `OpenFile`, `CloseFile`, `FStat`, `Stat`, `GetFileSize`, `ReadFile`, `WriteFile`, `CreateSymlink`, `Unlink`, `GetFileExists`, `CalculateMD5`, path completion, permissions, working directory, stdio, ASLR, and detach-on-error setters.
- Register APIs: `ReadRegister`, `ReadAllRegisters`, `WriteRegister`, `WriteAllRegisters`, `SaveRegisterState`, and `RestoreRegisterState`.
- Module/feature/trace APIs: `GetModuleInfo`, `GetModulesInfo`, `ReadExtFeature`, `GetQOffsets`, `ServeSymbolLookups`, `SendTraceSupported`, `SendTraceStart`, `SendTraceStop`, `SendTraceGetState`, and `SendTraceGetBinaryData`.
- Data helpers include `QOffsets`, `ParseOSType`, `DecodeProcessInfoResponse`, `ParseHostIOPacketResponse`, `ParseModuleSpec`, and `gdb_errno_to_system`.

## Control flow

Connection setup starts with `HandshakeWithServer`: reset discoverable state, send the initial ack, and negotiate no-ack mode with `QStartNoAckMode`. Capability queries are lazy. Many getters check a `LazyBool` or boolean support flag, send a probe packet the first time, cache yes/no, and disable future attempts on unsupported responses.

`GetRemoteQSupported` sends a feature-rich `qSupported` packet, stores the raw response, and parses semicolon-separated capabilities such as qXfer objects, qEcho, QPassSignals, multiprocess, memory tagging, save core, native signals, binary upload, reverse execution, multi-memory reads, multi-breakpoint support, supported compressions, watchpoint types, and packet size. Compression negotiation then sends `QEnableCompression` for the best locally supported remote algorithm.

Process and host discovery parse name/value packet responses. Host info can set architecture triples, byte order, pointer size, OS version/build/kernel, hostname, page size, and default packet timeout. Current process info similarly sets process architecture, pid caches, ELF ABI flags, standalone binary UUID/address/slide, and binary address lists.

Most commands construct a protocol packet with `StreamString` or `StreamGDBRemote`, send it through `SendPacketAndWaitForResponse`, and interpret `OK`, `E`, unsupported, JSON, XML, or `F` host-I/O responses. Multi-packet sequences such as thread-list discovery and symbol lookup acquire the base `Lock` and use no-lock send helpers to keep the response stream ordered.

File and platform operations map LLDB APIs to `vFile:*`, `qPlatform_*`, and related packets, using hex or escaped binary encoding where required. Register operations select the target thread using a suffix when supported or by sending `Hg` first. Extended feature reads loop over `qXfer:object:read:annex:offset,size` chunks until the server replies with the last chunk marker.

## Dependencies

This implementation depends on the base client/communication classes, `ProcessGDBRemote`, logging, `StringExtractorGDBRemote`, LLDB host/platform utilities, `ModuleSpec`, `MemoryRegionInfo`, `Target`, `UnixSignals`, structured data and JSON support, XML parsing for memory maps, LLVM Mach-O constants, optional compression macros, and standard chrono/math/optional/numeric utilities.

## Integration points

`ProcessGDBRemote` uses this class as its protocol client for almost every remote operation. The class consumes `GDBRemoteClientBase` locking and run-packet hooks, and its `OnRunPacketSent` override invalidates the cached current thread when execution resumes. It integrates with remote platform behavior through host I/O, shell, file, gdbserver-launch, and process-enumeration packets. It integrates with target/module state through module info queries and `ServeSymbolLookups`, which resolves requested remote symbols against the target image list. Trace command methods provide the wire protocol used by LLDB tracing features.

## Risks

The file has a large surface of cached capability flags; stale caches after exec or reconnect can cause LLDB to skip supported packets or retry unsupported packets. Packet parsers often accept partially decoded responses when at least one key is recognized, so malformed remote stubs can produce incomplete cached state. Architecture parsing has several fallback paths and assertions around pointer size and byte order, making wrong server metadata risky. Host I/O error mapping depends on `GDBRemoteErrno.def`; unknown remote errno values degrade to generic errors. Long responses such as XML memory maps, module JSON, trace binary data, and file transfers depend on max-packet-size, escaped-binary, and timeout handling inherited from the transport.

## Test/build signals

Build coverage should compile this file with the plugin target and optional compression configurations. Protocol tests should mock server replies for handshake/no-ack, `qSupported` feature parsing, compression selection, host/process info, vCont discovery, thread suffix fallback, process/thread list iteration, stop replies, breakpoint support disabling, memory-region fallback from `qMemoryRegionInfo` to `qXfer:memory-map`, host I/O `F` replies, register packets, qXfer chunk assembly, module JSON parsing, symbol lookup loops, and trace JSON/binary packets. Integration tests should run against lldb-server/debugserver variants because many branches exist solely for older or partial remote-stub behavior.
