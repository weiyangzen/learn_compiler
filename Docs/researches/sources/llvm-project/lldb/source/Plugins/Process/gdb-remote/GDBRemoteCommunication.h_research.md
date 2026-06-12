# Research: sources/llvm-project/lldb/source/Plugins/Process/gdb-remote/GDBRemoteCommunication.h

## Purpose

`GDBRemoteCommunication.h` declares the packet-level communication base for LLDB's gdb-remote plugin. It defines protocol enums, host-I/O stat layout, errno mapping, packet result states, timeout scoping, packet framing/parsing APIs, compression controls, packet history, and the local debugserver launch helper.

## Important APIs/data structures

- `GDBStoppointType`: protocol mapping for software breakpoints, hardware breakpoints, and watchpoints.
- `CompressionType`: negotiated packet compression modes: none, zlib deflate, LZFSE, LZ4, and LZMA.
- `GDBRemoteFStatData`: big-endian wire layout for `vFile:fstat` responses, statically asserted to 64 bytes.
- `GDBErrno`: generated protocol errno enum from `GDBRemoteErrno.def`, with `GDB_EUNKNOWN`.
- `GDBRemoteCommunication::PacketType`: invalid, standard, or notify packet categories.
- `GDBRemoteCommunication::PacketResult`: success and detailed send/reply/ack/disconnect/sequence-lock failure states.
- `ScopedTimeout`: RAII helper that only increases packet timeout and restores it on destruction.
- Protected packet APIs: `SendPacketNoLock`, `SendNotificationPacketNoLock`, `SendRawPacketNoLock`, `ReadPacket`, `WaitForPacketNoLock`, and `DecompressPacket`.
- State members: packet timeout, qEcho support, packet history, ack mode, platform/session flag, byte buffer plus mutex, and negotiated compression type.

## Control flow

Users of this base class send framed packets through the protected no-lock methods while higher layers decide sequencing. Incoming data flows through `ReadPacket`/`WaitForPacketNoLock` into `CheckForPacket`, which fills a `StringExtractorGDBRemote`. `ScopedTimeout` wraps operations known to take longer than the current default timeout. Compression is opt-in through `m_compression_type`; when enabled, received packet parsing attempts decompression before normal packet extraction.

## Dependencies

The header depends on LLDB core communication, socket/host config, argument parsing, `StringExtractorGDBRemote`, and `GDBRemoteCommunicationHistory`. It also relies on LLVM endian-support types for the fixed-size `GDBRemoteFStatData` wire fields. The local debugserver launch signature depends on `ProcessLaunchInfo`, `Args`, `Status`, and either a communication URL or shared file descriptor variant.

## Integration points

`GDBRemoteClientBase` inherits this class for client synchronization. `GDBRemoteCommunicationClient` uses the protected packet APIs and exposes higher-level protocol operations. Server-side gdb-remote communication classes in the same plugin also build on this transport. The `format_provider<PacketResult>` specialization integrates packet result values with LLVM formatting/logging.

## Risks

Most send/read methods are explicitly `NoLock`, so callers must provide sequencing externally. The byte buffer is protected by `m_bytes_mutex`, but protocol-level ordering is outside this class. `m_send_acks`, `m_supports_qEcho`, and `m_compression_type` are mutable protocol-negotiation state; changing them at the wrong time can desynchronize with the remote. The fixed `GDBRemoteFStatData` layout assumes the documented gdb remote big-endian stat structure and should not be treated as a native `struct stat`.

## Test/build signals

Compilation validates enum users, packet-result formatting, and the 64-byte `GDBRemoteFStatData` assertion. Tests should instantiate derived transports or fakes to verify packet result formatting, timeout scoping, ack-mode behavior, stat data decoding assumptions, and compression negotiation effects. Build coverage should include platforms with and without `HAVE_LIBCOMPRESSION` because private scratch-buffer members are conditionally declared.
