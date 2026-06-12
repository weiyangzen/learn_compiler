# Research: sources/llvm-project/lldb/source/API/SBCommunication.cpp

## Purpose
`SBCommunication.cpp` exposes a public wrapper for LLDB's communication channel abstraction. It supports connecting, disconnecting, reading, writing, read-thread management, and broadcaster access.

## Important APIs/Data Structures
The class owns or stores a `Communication` instance through `m_opaque`. APIs include `GetCloseOnEOF`, `SetCloseOnEOF`, connection state, `Read`, `Write`, `ReadThreadStart`, `ReadThreadStop`, `ReadThreadIsRunning`, read-thread bytes-received callback registration, `GetBroadcaster`, and broadcaster-class lookup.

## Control Flow
Methods validate the backing communication object and forward to private `Communication`. Read and write methods convert status results into `SBError` while returning byte counts. Read-thread callbacks are registered with the private communication object.

## Dependencies
Dependencies include `lldb/Core/Communication`, `SBBroadcaster`, `SBError`, and private status/error support.

## Integration Points
The class is used by API clients that need lower-level transport behavior, usually for process/plugin communication or scripted integrations. Its broadcaster exposes communication events to `SBListener`.

## Risks
Timeout and EOF semantics depend on the underlying communication implementation. Callback baton ownership and thread lifetime require care. Invalid communication objects generally return false/zero with error status rather than throwing.

## Test/Build Signals
Tests should cover invalid objects, read/write success and failure, EOF close behavior, read-thread start/stop/is-running, byte callbacks, and listener registration through the broadcaster.
