# Research: sources/llvm-project/lldb/include/lldb/Core/ThreadedCommunication.h

## Purpose
Extends `Communication` with a background read thread and broadcaster behavior for asynchronous connection input.

## Important APIs/Data Structures
`ThreadedCommunication` derives from `Communication` and `Broadcaster`. It defines `ReadThreadBytesReceived` callback type, overrides `Disconnect` and `SetConnection`, and exposes `StartReadThread`, `StopReadThread`, `JoinReadThread`, `GetStaticBroadcasterClass`, `GetBroadcasterClass`, and `GetCachedBytes`.

## Control Flow
After a connection is set, clients start a read thread. Incoming bytes are cached and/or sent through callbacks/events. Shutdown flows through stop/join and disconnect, allowing consumers to drain cached bytes.

## Dependencies
Uses `Communication`, `Connection`, `Broadcaster`, `HostThread`, `Predicate`, `Status`, LLDB connection-status enums, and byte buffers.

## Integration Points
Debugger transports, remote protocols, and process communication layers can use it to decouple reading from command execution.

## Risks
Read-thread lifecycle ordering is delicate: disconnect, stop, and join must not race with connection replacement or cached-byte access.

## Test/Build Signals
Tests should cover start/stop/join idempotence, cached byte retrieval, disconnect while blocked in read, and broadcaster class identity.
