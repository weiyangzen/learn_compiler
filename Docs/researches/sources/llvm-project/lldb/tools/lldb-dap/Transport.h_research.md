# Research: sources/llvm-project/lldb/tools/lldb-dap/Transport.h

## Purpose

`Transport.h` declares lldb-dap's DAP transport class and protocol descriptor. It adapts LLDB's generic HTTP-delimited JSON transport to the protocol message types used by lldb-dap.

## Important APIs and Data Structures

- `ProtocolDescriptor` aliases `protocol::Id`, `protocol::Request`, `protocol::Response`, and `protocol::Event` for the templated transport.
- `Transport` final inherits from `lldb_private::transport::HTTPDelimitedJSONTransport<ProtocolDescriptor>`.
- The constructor accepts a lldb-dap `Log`, `MainLoop`, input `IOObjectSP`, and output `IOObjectSP`.
- `Log(llvm::StringRef)` overrides the base logging hook.

## Control Flow

The header defines the type relationship: DAP packets are decoded and encoded by the base transport using the lldb-dap protocol descriptor, while the derived class customizes logging. Runtime reading and writing are handled by the inherited transport implementation.

## Dependencies

It depends on `DAPForward.h`, `Protocol/ProtocolBase.h`, LLDB `JSONTransport`, LLDB forward declarations, and LLVM `StringRef`.

## Integration Points

The adapter creates `Transport` around stdin/stdout or other `IOObjectSP` streams and registers it with the main loop. Request dispatch, response sending, event sending, and packet logging all pass through this abstraction.

## Risks

The descriptor aliases must remain in sync with `ProtocolBase.h`; mismatches would break JSON transport template expectations. Because `Transport` is final and stores a `Log &`, lifetime and ownership must be managed by the adapter object that creates it. Changes to base transport framing affect DAP client compatibility.

## Test and Build Signals

Build signals include successful template instantiation of `HTTPDelimitedJSONTransport<ProtocolDescriptor>`. Runtime signals include successful initialize request parsing, response/event emission, client disconnect handling, and transport logs in adapter log files.
