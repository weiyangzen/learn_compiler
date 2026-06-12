# Research: sources/llvm-project/lldb/tools/debugserver/source/RNBRemote.cpp

## Purpose

`RNBRemote.cpp` implements LLDB debugserver's gdb-remote protocol engine for Darwin targets. It translates incoming remote packets into DNB/debug nub operations, builds gdb-remote replies, manages packet acknowledgements, supports a background socket reader, reports stop/thread/process state, and exposes Apple-specific features such as dyld state, dispatch queue metadata, memory tagging, compression, attach diagnostics, and process/library JSON queries.

The file is the implementation body for `RNBRemote`: packet table construction, transport framing, launch setup, memory/register access, process control, breakpoint/watchpoint handling, host/process metadata, XML register discovery, JSON thread/library replies, and compression all live here.

## Important APIs and Data Structures

- Packet transport helpers:
  - `CommDataReceived()` splits incoming socket data into complete gdb-remote packets.
  - `GetPacketPayload()` verifies packet framing/checksums and emits acknowledgements.
  - `GetPacket()` maps payload prefixes to `RNBRemote::Packet` dispatch entries.
  - `SendPacket()` frames, optionally compresses, checksums, writes, and waits for ACK unless no-ack mode is active.
  - `SendErrorPacket()` optionally appends ASCII-hex error strings after `QEnableErrorStrings`.
- Packet table:
  - `CreatePacketTable()` registers packet abbreviations with normal and async callbacks. Prefix ordering is semantically important, especially `MultiMemRead` before `M`.
- Encoding/parsing helpers:
  - `binary_encode_char()`, `binary_encode_data_vector()`, and `binary_encode_string()` escape gdb binary-packet metacharacters.
  - `decode_hex_ascii_string()`, `decode_binary_data()`, `append_hex_value()`, and `append_hexified_string()` convert between protocol encodings and native bytes/strings.
  - JSON helper functions parse simple one-level JSON fields manually for older packet formats.
- Register metadata:
  - `register_map_entry_t`, `g_dynamic_register_map`, `g_reg_entries`, and `g_num_reg_entries` represent debugserver register numbering, offsets, DNB register info, value-container registers, and invalidate registers.
  - `InitializeRegisters()` discovers register sets from `DNBGetRegisterSetInfo()`.
  - `GenerateTargetXML*()` and `HandlePacket_qXfer()` expose register descriptions through `qXfer:features:read:target.xml`.
- Stop/thread reporting:
  - `SendStopReplyPacketForThread()` builds `T` stop replies with signal/exception mapping, thread IDs, expedited registers, optional thread lists, stack memory, watchpoint detail, exec reason, and dyld-added binaries.
  - `GetJSONThreadsInfo()`, `HandlePacket_jThreadsInfo()`, and `HandlePacket_jThreadExtendedInfo()` emit richer JSON thread and activity information.
- Process/memory/register handlers:
  - `HandlePacket_m()`, `M()`, `x()`, `X()`, and `MultiMemRead()` read/write target memory in hex, binary, and batched forms.
  - `HandlePacket_p()` and `P()` read/write one register.
  - `HandlePacket_SaveRegisterState()` and `RestoreRegisterState()` save/restore thread register contexts.
  - `HandlePacket_MemoryRegionInfo()` and `qMemTags()` report memory attributes and MTE tags.
- Process control:
  - `HandlePacket_c()`, `C()`, `s()`, `S()`, `D()`, `k()`, `stop_process()`, and `v()` resume, signal, step, detach, kill, interrupt, attach, and handle `vCont`.
  - `ExecuteBreakpointRequest()` serves both `HandlePacket_z()` and `HandlePacket_jMultiBreakpoint()`.
- Feature/metadata handlers:
  - `qSupported`, `qHostInfo`, `qProcessInfo`, `qGDBServerVersion`, `qRegisterInfo`, `qSymbol`, `qShlibInfoAddr`, `qGetPid`, `qC`, `qThreadInfo`, `qThreadStopInfo`, `qThreadExtraInfo`.
  - JSON dyld/library/shared-cache handlers call DNB JSON-producing APIs and binary-escape the results.
- Compression:
  - `QEnableCompression`, `EnableCompressionNextSendPacket()`, `GetCompressionType()`, and `CompressString()` negotiate and encode `N`/`C<size>:` compressed packet payloads using Apple's `compression` framework.

## Control Flow

Construction initializes local state, default payload size, no-ack/compression flags, and calls `CreatePacketTable()`. The destructor stops the remote reader thread.

The receive path starts with `StartReadRemoteDataThread()`, which spawns `ThreadFunctionReadRemoteData()`. That thread loops on `GetCommData()`, reads from `RNBSocket`, and passes bytes to `CommDataReceived()`. `CommDataReceived()` appends partial data, recognizes one-byte ACK/NACK/halt packets and `$...#xx` packets, queues complete packets in `m_rx_packets`, and sets `RNBContext::event_read_packet_available`.

The dispatch path calls `HandleReceivedPacket()` for stopped-state packets or `HandleAsyncPacket()` for running-state packets. Both call `GetPacket()`, which consumes a queued packet, validates checksums in `GetPacketPayload()`, locates a prefix match in `m_packets`, and invokes the selected callback. Unsupported packets are answered with an empty response through `HandlePacket_UNIMPLEMENTED()`.

The send path calls `SendPacket()`. Payloads are optionally compressed, wrapped as `$payload#checksum`, written to `m_comm`, and, unless `m_noack_mode` is true, followed by a blocking wait for an ACK packet through `GetPacket(..., wait=true)`.

Process-control handlers generally do not send `OK` after resume/step. They call `DNBProcessResume()` with `DNBThreadResumeActions` and let a later stop/exit event produce the stop reply. Stop replies are produced by `HandlePacket_last_signal()` or explicit stop-info queries, which call `SendStopReplyPacketForThread()`.

Launch and configuration packets mutate `RNBContext` before a process exists: arguments, environment, stdio paths, working directory, launch architecture, ASLR, ignored exceptions, process events, and detach-on-error. Once a process exists, many of these handlers reject changes.

Attach flow is handled inside `HandlePacket_v()`. It supports `vAttach`, `vAttachName`, `vAttachWait`, `vAttachOrWait`, and `vCont`. Attach failures run through Darwin-specific diagnostics for missing process, already-debugged process, UID mismatch, non-interactive sessions, and developer-mode authorization state.

## Dependencies

This file is tightly coupled to Darwin and debugserver internals:

- DNB/debug nub: process launch/attach/resume/interrupt/kill/detach, memory, registers, threads, breakpoints, watchpoints, profiling, dyld, genealogy, binary/library info, CPU/OS metadata, and deployment info.
- `RNBContext`, `RNBSocket`, `PThreadEvent`, and `DNBTimer`: protocol state, transport, event synchronization, and timing/logging.
- `StdStringExtractor`, `DNBDataRef`, `JSON`, and `JSONGenerator`: packet field parsing, inferior memory parsing, JSON parsing, and JSON emission.
- Darwin/Mach/System APIs: Mach exception types, Mach-O headers/load commands, task/thread state, sysctl/libproc process information, audit sessions, authorization services, CoreFoundation, Security, passwd lookup, `pthread`, and Apple `compression`.
- Platform conditionals: many features vary by Apple OS family, architecture, and optional headers such as `os/security_config.h`.

## Integration Points

- LLDB remote protocol client: The implementation defines the server side of packet negotiation, packet framing, no-ack mode, qSupported feature strings, qXfer target XML, memory/register operations, stop replies, and JSON extension packets.
- Debug nub/DNB backend: All actual target effects are delegated to DNB APIs. `RNBRemote` is mainly the protocol-to-DNB adapter.
- Process lifecycle: `RNBContext` stores launch arguments/configuration and the current process ID; DNB APIs transition from launch/attach setup to live process control.
- Register discovery: DNB-provided register sets are converted to debugserver register numbers and reused by `qRegisterInfo`, `p/P`, stop replies, JSON thread info, and target XML.
- Dyld and binary loading: Stop replies, `jGetLoadedDynamicLibrariesInfos`, `jGetDyldProcessState`, `jGetSharedCacheInfo`, `qShlibInfoAddr`, and Mach-O scanning expose dynamic-loader state to LLDB.
- Dispatch queues and genealogy: `qSymbol` discovers `dispatch_queue_offsets`, then thread JSON and extended info use DNB genealogy/dispatch helpers to enrich thread metadata.
- Security and attach diagnostics: attach failure responses integrate with macOS audit, authorization database, UID checks, process-debugging state, and developer-mode conditions.

## Risks

- Prefix packet matching is fragile. New packets must be ordered carefully in `CreatePacketTable()` to avoid shorter prefixes capturing longer packets.
- Packet parsing is mostly manual C string parsing. Many handlers rely on `strtoul`/`strtoull`, `errno`, and delimiter checks; malformed edge cases can easily desynchronize behavior or return inconsistent error codes.
- `HandlePacket_X()` decodes binary data from `c` after length parsing rather than an explicitly advanced payload pointer, which is subtle and should be covered by packet tests before modification.
- Compression uses static scratch-buffer state inside `CompressString()`. It assumes serialized packet sending; concurrent senders or compression-mode changes would be risky.
- `SendPacket()` waits for ACKs by consuming from the same receive queue as normal packets. Protocol desynchronization, unsolicited packets, or incorrect no-ack negotiation can block or misroute traffic.
- Register map globals are process/architecture-sensitive and must be refreshed on exec. Missing refreshes can produce stale register descriptions or wrong offsets.
- JSON parsing helpers for some packets are ad hoc and support only simple shallow structures. They should not be extended for complex JSON without using `JSONParser`.
- Stop replies pack many optional fields into one packet. Packet-size limits, compression negotiation, and `m_max_payload_size` behavior matter when thread counts, register sets, or binary metadata are large.
- Darwin-specific behavior is highly conditional. Code paths for watchOS, iOS, tvOS, bridgeOS, xros, simulator, translated x86_64, memory tagging, and developer mode need platform-specific validation.
- Attach diagnostics are ordered intentionally; changing their order can alter user-facing error explanations.

## Test and Build Signals

- Build should be validated in the Apple debugserver configuration because this file includes Apple-only headers and APIs (`CoreFoundation`, `Security`, Mach, libproc, audit, compression).
- Packet dispatch tests should verify `CreatePacketTable()` matching for ambiguous prefixes (`M` vs `MultiMemRead`, `vCont;` vs `vCont?`, `Z`/`z` variants) and unsupported-packet fallback.
- Transport tests should cover checksum success/failure, ACK/NACK behavior, no-ack mode, partial packet buffering, unexpected junk bytes, and blocking wait behavior in `SendPacket()`.
- Memory/register tests should cover `m/M/x/X/MultiMemRead`, zero-length probes, partial reads, oversized multi-read rejection, thread-suffix register packets, register save/restore, and register XML chunks.
- Process-control integration tests should cover continue, step, signal-continue, signal-step, halt, detach, kill, `vCont`, and attach variants against a real or mocked DNB backend.
- Stop-reply tests should cover signal, Mach exception translation, exec refresh, watchpoint details, thread-list-in-stop-reply, expedited registers, stack memory, and dyld-added-binaries fields.
- Feature tests should validate `qSupported`, compression negotiation, `QEnableErrorStrings`, `qHostInfo`, `qProcessInfo`, memory tagging, watchpoint support, profiling packets, and `qXfer:features:read:target.xml`.
- JSON tests should include `jThreadsInfo`, `jThreadExtendedInfo`, `jGetLoadedDynamicLibrariesInfos`, `jGetSharedCacheInfo`, `jGetDyldProcessState`, and `jMultiBreakpoint`, including empty/no-process/error replies.
