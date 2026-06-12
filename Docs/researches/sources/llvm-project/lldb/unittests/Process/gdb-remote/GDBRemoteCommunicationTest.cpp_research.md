# Research: sources/llvm-project/lldb/unittests/Process/gdb-remote/GDBRemoteCommunicationTest.cpp

## Purpose
This unit test validates base `GDBRemoteCommunication` packet decoding, checksum handling, ACK behavior, escaped characters, run-length encoding, and invalid packet detection.

## Important APIs/Data Structures
`TestClient` exposes `ReadPacket` with a one-second timeout. The fixture pairs it with `MockServer` over a socket pair. It uses `StringExtractorGDBRemote`, `GDBRemoteCommunication::PacketResult`, and `GDBRemoteCommunication::PacketType`.

## Control Flow
`ReadPacket` writes raw wire packets from the server side, asks the client to decode them, verifies decoded payload text, and checks that an ACK is sent. Cases include empty packets, ordinary payloads, escaped `}`, RLE expansion, and spurious ACK/NAK prefixes. `CheckForPacket` calls the parser directly on byte ranges and verifies standard, invalid, and notify classification.

## Dependencies
Dependencies include `GDBRemoteTestUtils`, `ConnectionFileDescriptor`, socket support, and LLVM testing error helpers.

## Integration Points
This is a low-level protocol parser regression suite used beneath both gdb-remote client and server code. It documents how LLDB accepts or rejects packet syntax before higher-level packet handlers see payloads.

## Risks
Coverage is intentionally parser-focused and does not exercise long streams, timeout synchronization, or concurrent packet traffic. Exact RLE and escape behavior is sensitive to protocol changes.

## Test/Build Signals
Passing tests signal that core gdb-remote packet framing, checksums, ACK emission, and malformed RLE/escape rejection remain intact.
