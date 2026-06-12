# Research: sources/llvm-project/lldb/source/Plugins/Process/gdb-remote/GDBRemoteCommunicationServer.cpp

## Purpose

`GDBRemoteCommunicationServer.cpp` implements the common server-side packet dispatch loop and response helpers for LLDB's GDB remote protocol servers. It is the base layer used by both platform-style and LLGS-style servers: it reads a packet, classifies it, finds a registered handler, sends fallback responses for unsupported packets, and provides uniform helpers for OK, error, unimplemented, ill-formed, and JSON responses.

## Important APIs and Data Structures

- `GDBRemoteCommunicationServer::RegisterPacketHandler` inserts a handler into `m_packet_handlers`, keyed by `StringExtractorGDBRemote::ServerPacketType`.
- `GetPacketAndSendResponse` is the central read-dispatch-respond method. It returns a `PacketResult` and updates `Status &error`, `bool &interrupt`, and `bool &quit`.
- `Handle_QErrorStringEnable` enables richer error packets by setting `m_send_error_strings`.
- `SendErrorResponse(uint8_t)` formats classic `E NN` packet responses.
- `SendErrorResponse(const Status &)` maps POSIX statuses to protocol error codes and optionally appends a hex-encoded error string.
- `SendErrorResponse(llvm::Error)` converts normal errors to `Status`, while treating `UnimplementedError` as an unimplemented packet.
- `SendUnimplementedResponse` sends an empty response, which is the GDB remote convention for unsupported packets.
- `SendIllFormedResponse` logs malformed input and sends `E03`.
- `SendJSONResponse` serializes `llvm::json::Value`, escapes it for the remote protocol, and sends it.

## Control flow

Construction initializes the base transport, sets `m_exit_now` false, and registers the built-in `QEnableErrorStrings` handler. Derived servers add packet handlers later through `RegisterPacketHandler` or wrapper helpers.

`GetPacketAndSendResponse` reads one packet with `ReadPacket`. On success, it asks the packet extractor for a server packet type. ACK and NACK packets are ignored. Invalid packets set an error and request quit. Unimplemented packet types or missing handlers receive the empty unimplemented response. Registered handlers are called with a packet copy plus references for status, interrupt, and quit control.

If reading fails and the communication object is disconnected, the method reports lost connection and asks the caller to quit. If still connected, it reports timeout. After handler execution, `m_exit_now` is checked and propagated into `quit`. This lets asynchronous callbacks request server termination without every handler having to return a special code.

Response helpers consistently call `SendPacketNoLock`, implying callers are already inside the server's packet sequencing context. JSON responses use `StreamGDBRemote::PutEscapedBytes` so special protocol characters do not corrupt the packet.

## Dependencies

- `GDBRemoteCommunicationServer.h` provides the class definition and handler map.
- `GDBRemoteCommunication` supplies transport operations such as `ReadPacket`, `SendPacketNoLock`, connection state, and `PacketResult`.
- `StringExtractorGDBRemote` classifies and parses incoming packets.
- `Status`, `StreamString`, `StreamGDBRemote`, `Log`, `UnimplementedError`, and LLVM `json`/`Error` APIs provide response construction and error mapping.
- `ProcessGDBRemoteLog.h` supplies packet-log categories.

## Integration points

- `GDBRemoteCommunicationServerCommon` derives from this class and registers common platform/process/file packet handlers.
- `GDBRemoteCommunicationServerLLGS` derives further and registers the concrete debug-server packet surface.
- Main-loop code calls `GetPacketAndSendResponse` to process pending packets and obeys the returned `quit`/`error` state.
- Client-side `QEnableErrorStrings` support integrates with `m_send_error_strings` and changes the shape of error packets for better diagnostics.

## Risks

- Handler lambdas receive `StringExtractorGDBRemote packet` by value in registration sites. This is deliberate for handler isolation but can surprise code that expects parser position changes to escape.
- `SendErrorResponse(const Status &)` only preserves POSIX error codes directly; non-POSIX errors collapse to `0xff` unless error strings are enabled.
- `SendErrorResponse(llvm::Error)` consumes and classifies the error. Unimplemented errors become empty responses, so callers must choose error categories carefully.
- Invalid packet handling sets `quit = true`, which can terminate sessions aggressively if packet classification regresses.
- All responses use `SendPacketNoLock`; misuse outside the expected packet lock/sequence context can create transport races.

## Test/Build Signals

- Packet dispatch tests should cover registered handlers, missing handlers, invalid packets, unimplemented packet types, ACK/NACK packets, read timeout, and lost connection.
- Error-response tests should cover classic `E NN`, string-enabled errors, `llvm::Error` conversion, and `UnimplementedError`.
- JSON packet tests should verify escaping of characters significant to the GDB remote framing protocol.
- Build failures here usually indicate changes in `StringExtractorGDBRemote::ServerPacketType`, transport `PacketResult`, LLVM error handling, or LLDB `Status` APIs.
