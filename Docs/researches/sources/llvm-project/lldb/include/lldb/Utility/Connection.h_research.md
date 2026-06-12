# Research: sources/llvm-project/lldb/include/lldb/Utility/Connection.h

## Purpose

`Connection.h` declares the abstract low-level two-way communication interface used by higher-level LLDB communication classes.

## Important APIs and Data Structures

- `Connection` is a non-copyable abstract base.
- Virtual APIs include `Connect()`, `Disconnect()`, `IsConnected()`, `Read()`, `Write()`, `GetURI()`, `InterruptRead()`, and optional `GetReadObject()`.
- `Read()` uses `Timeout<std::micro>`, reports `ConnectionStatus`, and can fill a `Status`.

## Control Flow

Subclasses establish a connection from a URL-like string, perform blocking or timed reads/writes, and report status/error details to callers. `InterruptRead()` lets another thread cause an in-progress read to return with interrupted status unless data is already available.

## Dependencies

The header depends on LLDB connection status enums, `Status`, `Timeout`, `IOObjectSP`, LLVM `StringRef`, and standard strings.

## Integration Points

`Communication`-style layers use `Connection` implementations for pipes, sockets, serial links, or platform-specific transports. `GetReadObject()` can integrate with wait/select loops when supported.

## Risks

Timeout and interrupt semantics must be implemented consistently by subclasses. `Read()` may return data instead of an interrupt if bytes are already waiting, leaving the interrupt queued for the next read. Error pointers are optional and must be checked before writing.

## Test/Build Signals

Signals include connect/disconnect status reporting, timed read behavior, write byte counts, interrupting blocked reads, URI reporting for connected transports, and null read object for non-waitable transports.
