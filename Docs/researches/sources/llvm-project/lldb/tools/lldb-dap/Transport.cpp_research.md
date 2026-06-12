# Research: sources/llvm-project/lldb/tools/lldb-dap/Transport.cpp

## Purpose

`Transport.cpp` implements the lldb-dap transport wrapper around LLDB's HTTP-delimited JSON transport. Its only adapter-specific behavior is routing forwarded transport log messages into the lldb-dap log.

## Important APIs and Data Structures

- `Transport::Transport` constructs the base `HTTPDelimitedJSONTransport` with the main loop and input/output objects, then stores the lldb-dap `Log`.
- `Transport::Log` overrides the base transport logging hook and calls `m_log.Emit`.

## Control Flow

Construction wires the transport into a `MainLoop` and the chosen input/output streams. When the base transport wants to log a message, the override emits it directly through lldb-dap logging rather than adding another formatting layer.

## Dependencies

The file depends on `Transport.h`, `DAPLog.h`, LLDB forward declarations, and LLVM `StringRef`. Namespaces are imported for LLVM, LLDB, and LLDB private transport types.

## Integration Points

This implementation is the communication path between lldb-dap and its DAP client. It integrates the generic `HTTPDelimitedJSONTransport` framing and parsing with adapter-specific logging used for diagnostics and test logs.

## Risks

The wrapper is thin, so most protocol I/O risk lives in the base transport and stream objects. Logging is emitted directly because it has already been forwarded; changing that behavior could duplicate prefixes or alter test log expectations. The referenced `Log` object must outlive the transport.

## Test and Build Signals

Signals include successful adapter startup with connected input/output streams, correctly framed DAP messages over the base transport, and expected log output from transport-level diagnostics.
