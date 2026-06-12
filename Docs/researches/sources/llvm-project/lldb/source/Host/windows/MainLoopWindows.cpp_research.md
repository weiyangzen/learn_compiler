# Research: sources/llvm-project/lldb/source/Host/windows/MainLoopWindows.cpp

## Purpose
Implements LLDB's Windows `MainLoop` event dispatcher over sockets, pipes/console handles, scheduled callbacks, and explicit interrupt events.

## Important APIs/Data Structures
Important types are `MainLoopWindows`, `IOEvent`, `PipeEvent`, and `SocketEvent`. Key methods include `Poll`, `RegisterReadObject`, `UnregisterReadObject`, `Run`, and `Interrupt`.

## Control Flow
`RegisterReadObject` creates a `SocketEvent` for socket IO objects or a `PipeEvent` for char/pipe handles. `PipeEvent` owns a monitor thread that performs zero-byte overlapped reads and signals readiness when bytes are available. `SocketEvent` arms readiness through `WSAEventSelect`. `Poll` calls `WillPoll`, waits with `WSAWaitForMultipleEvents`, calls `DidPoll`, and reports the signaled index. `Run` dispatches the callback for a ready object or resets the interrupt event, then processes queued callbacks.

## Dependencies
Uses LLDB `MainLoopBase`, `IOObject`, `Socket`, `Status`, Windows events, overlapped pipe APIs, Winsock event APIs, and C++ threads/atomics.

## Integration Points
Supports asynchronous host services on Windows, including socket accept/read loops and pipe-backed process output handling.

## Risks
`WSAWaitForMultipleEvents` has a maximum event count, so many registered handles can exceed platform limits. Pipe readiness depends on a per-handle monitor thread and correct cancellation in the destructor. Only character and pipe file types are supported for non-socket objects. Timeout is treated as interrupt event wakeup.

## Test/Build Signals
Tests should cover socket readiness, pipe readiness, unregister cleanup, interrupt wakeups, callback scheduling, timeout behavior, and unsupported file type errors. Build signals are Winsock and overlapped IO APIs.
