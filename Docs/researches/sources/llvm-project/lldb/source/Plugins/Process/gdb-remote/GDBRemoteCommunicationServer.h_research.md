# Research: sources/llvm-project/lldb/source/Plugins/Process/gdb-remote/GDBRemoteCommunicationServer.h

## Purpose

`GDBRemoteCommunicationServer.h` declares the abstract server-side dispatch foundation for LLDB's GDB remote protocol implementations. It extends `GDBRemoteCommunication` with a packet-handler registry, a single-packet dispatch API, common response helpers, and server termination/error-string state shared by platform and LLGS servers.

## Important APIs and Data Structures

- `PacketHandler` is a `std::function` taking a `StringExtractorGDBRemote &`, `Status &`, `bool &interrupt`, and `bool &quit`, and returning `PacketResult`. This is the handler ABI used by derived servers.
- `RegisterPacketHandler` binds a `ServerPacketType` to a handler.
- `GetPacketAndSendResponse` reads one packet from the connection and dispatches it.
- `m_packet_handlers` is the server packet dispatch table.
- `m_exit_now` is a server-owned termination flag that asynchronous paths can set.
- `m_send_error_strings` controls whether error replies include hex-encoded human-readable status text.
- Protected helpers provide standard response behavior: `Handle_QErrorStringEnable`, `SendErrorResponse`, `SendUnimplementedResponse`, `SendIllFormedResponse`, `SendOKResponse`, and `SendJSONResponse`.

## Control flow

Derived classes construct the base server, then register packet handlers keyed by the packet classifier in `StringExtractorGDBRemote`. The main loop calls `GetPacketAndSendResponse`, which consumes one packet, determines its type, invokes the registered handler, and returns a packet result to the caller.

The header establishes that handlers can request an interrupt or session quit through reference parameters. It also establishes that response formatting should be centralized: even derived classes use the protected helpers rather than open-coding OK/error/JSON packet construction.

Copy construction and assignment are deleted, which is important because the server owns transport state and a handler map of closures that often capture `this`.

## Dependencies

- `GDBRemoteCommunication.h` is the base transport and packet framing layer.
- `StringExtractorGDBRemote` provides server packet type classification and packet parsing.
- LLDB `Status` carries handler errors.
- LLVM `Error`, `Expected`, and JSON values support modern typed error and JSON responses.
- `ProcessGDBRemote` is forward-declared for plugin context, although this header's base class does not directly expose process operations.

## Integration points

- `GDBRemoteCommunicationServerCommon` uses this as its base for common platform, file, launch, host-info, and process-list packet handlers.
- `GDBRemoteCommunicationServerLLGS` builds on the common server to implement process debugging packets.
- Main-loop code integrates through `GetPacketAndSendResponse` and observes `quit`, `interrupt`, and `Status`.
- Client error-string negotiation integrates through the built-in `QEnableErrorStrings` packet handler and `m_send_error_strings`.

## Risks

- Handler signatures are broad and mutable; derived handlers must set `error`, `interrupt`, and `quit` consistently when they need control-flow effects.
- `m_packet_handlers` is a mutable map with no synchronization in this header. Registration should be complete before concurrent packet dispatch.
- The class stores handler closures. Capturing invalid references or registering handlers before derived object state is ready can lead to lifetime bugs.
- The error-string mode changes wire protocol output. Clients that do not negotiate it should continue receiving compact error packets.

## Test/Build Signals

- Dispatch-table tests should verify that derived registration maps each packet type to the intended handler.
- Compile-time breakage will happen when `PacketHandler` parameters or `PacketResult` definitions change, especially in derived class registration lambdas.
- Protocol tests should cover both old-style error replies and `QEnableErrorStrings` replies.
- Main-loop tests should verify that `m_exit_now` and handler-provided `quit` are honored after packet handling.
