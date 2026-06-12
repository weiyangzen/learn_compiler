# Research: sources/llvm-project/lldb/include/lldb/API/SBCommunication.h

## Purpose
`SBCommunication` exposes a public communication channel wrapper for LLDB clients. It handles connections, reads/writes, read-thread events, and byte-received callbacks.

## Important APIs and Data Structures
The class defines broadcast bits for disconnect, read-thread bytes, read-thread exit/should-exit, packet availability, and all events. Methods include broadcaster access, `AdoptFileDesriptor`, `Connect`, `Disconnect`, `IsConnected`, close-on-EOF settings, `Read`, `Write`, read-thread start/stop/status, and read-thread callback registration. It wraps a `ThreadedCommunication *` plus ownership flag.

## Control Flow
Clients connect or adopt a file descriptor, perform synchronous reads/writes, or start a read thread that broadcasts events and invokes byte callbacks. Disconnect and EOF update connection status.

## Dependencies
The header includes `SBDefines.h` and `SBError.h`, and references `SBBroadcaster` and connection status enums.

## Integration Points
It participates in LLDB's event system through `SBBroadcaster`. It is useful for remote/debug-server style transport examples and lower-level API clients.

## Risks
The method name `AdoptFileDesriptor` contains a spelling error that is part of the API surface. Ownership of adopted descriptors must be correct. Threaded reads require callback lifetime and synchronization discipline.

## Test/Build Signals
Tests should cover connect/disconnect, descriptor adoption with ownership variants, read/write status, close-on-EOF, read-thread events, and callbacks. Header compile and ABI compatibility are build signals.
