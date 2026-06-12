# Research: sources/llvm-project/lldb/source/Plugins/Process/gdb-remote/GDBRemoteCommunication.cpp

## Purpose

`GDBRemoteCommunication.cpp` implements the low-level gdb-remote packet transport. It frames outgoing packets, receives and validates incoming packets, manages acknowledgements, expands gdb run-length and escaped binary encodings, optionally decompresses compressed packets, synchronizes after timeouts, launches local debugserver/lldb-server stubs, records packet history, and formats packet result values.

## Important APIs/data structures

- Constructor/destructor: initialize timeout, qEcho discovery state, packet history, ack mode, platform/session mode, compression state, and disconnect/free decompression scratch on destruction.
- `CalculcateChecksum`, `SendPacketNoLock`, `SendNotificationPacketNoLock`, and `SendRawPacketNoLock`: produce `$payload#checksum` or `%notify:payload#checksum` frames and write them to the connection.
- `GetAck`, `SendAck`, `SendNack`, `ReadPacket`, and `WaitForPacketNoLock`: implement ack-aware reads and request/response waiting.
- `CheckForPacket`: buffers bytes, detects ack/nack/control-C/standard/notify packets, validates checksums, logs history, sends ack/nack, expands RLE/escaped data, and returns a `PacketType`.
- `DecompressPacket`: recognizes `$C`/`%C` compressed and `$N`/`%N` uncompressed-wrapper packets, validates checksum, unescapes compressed bytes, uses libcompression or zlib, and replaces the first packet with an ordinary decompressed frame.
- `StartDebugserverProcess`: builds and launches the local stub command line and synchronizes on a pipe or inherited fd.
- `ScopedTimeout`: temporarily increases packet timeout for a scope.
- `ExpandRLE`: static helper for gdb `*` repeat encoding and `}` binary escaping.

## Control flow

Sending a normal packet writes `$`, payload, `#`, checksum, then delegates to `SendRawPacketNoLock`. The raw sender optionally delays for packet-test settings, writes all bytes, logs packet history, and waits for an ack unless ack mode is disabled or explicitly skipped.

Receiving first asks `CheckForPacket` to parse cached bytes. If no complete packet is cached, `WaitForPacketNoLock` reads from the `Communication` connection until a complete packet, timeout, or disconnect. On timeout with sync enabled, it sends `qEcho:N` if supported or `qC` otherwise, then waits for a unique response to realign the response stream. Failure to resynchronize disconnects the transport.

`CheckForPacket` appends new bytes under `m_bytes_mutex`, optionally decompresses the first packet, finds valid packet boundaries, discards junk before the next plausible packet marker, logs binary or text packets, expands RLE and escaped content into `StringExtractorGDBRemote`, validates checksums for `$` and `%` packets, sends ack/nack when enabled, erases consumed bytes, and distinguishes standard from notify packets.

`StartDebugserverProcess` configures the remote stub arguments, optional fd/url/pipe synchronization, environment-driven logging flags, inferior args, file actions, and then launches and waits until the stub signals readiness.

## Dependencies

This file depends on the base LLDB `Communication` API for `Read`, `Write`, `WriteAll`, connection status, and disconnects. It uses `ProcessGDBRemote` settings, logging helpers, packet history, `StreamString`, `StringExtractorGDBRemote`, host process/pipe/filesystem/platform utilities, XML-independent LLVM support utilities, optional Apple's `compression.h`, and optional `zlib.h`.

## Integration points

`GDBRemoteClientBase` and gdb-remote server classes use this as their packet layer. `GDBRemoteCommunicationClient` negotiates compression and no-ack mode by changing `m_compression_type` and `m_send_acks`, which directly affects this file's send/receive paths. Packet history integrates with debugging/logging output. Local launch flows use `StartDebugserverProcess` to bring up the stub that this transport later connects to.

## Risks

Packet parsing is stateful: stale bytes in `m_bytes` can affect future reads if boundary detection, decompression, or checksum handling is wrong. The checksum condition in `CheckForPacket` uses a permissive digit check before parsing, so malformed checksums must be covered by tests. Decompression replaces only the first packet in a possibly multi-packet buffer, so size calculations around `hash_mark_idx` and `size_of_first_packet` are critical. Timeout resynchronization assumes `qEcho` or `qC` can produce a unique enough response; unsupported or buggy stubs can force disconnect. Compression support depends on build-time macros and linked libraries matching runtime negotiation.

## Test/build signals

Unit-style packet tests should cover ack/nack/control-C parsing, complete and partial packet buffering, junk-byte discard, checksum success/failure, notify packets, RLE expansion, escaped binary bytes, no-ack mode, sync-on-timeout success and failure, and compressed `$C`/`$N` packets for each enabled compression backend. Build signals include successful compilation under `LLVM_ENABLE_ZLIB` and `HAVE_LIBCOMPRESSION` combinations and link success with the optional libraries selected by CMake.
