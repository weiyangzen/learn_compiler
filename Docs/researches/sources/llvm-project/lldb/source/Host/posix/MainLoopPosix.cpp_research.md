# Research: sources/llvm-project/lldb/source/Host/posix/MainLoopPosix.cpp

## Purpose
Implements LLDB's POSIX `MainLoop` readiness and signal dispatch mechanism. It multiplexes registered read objects, scheduled callbacks, signal handling, and explicit interrupts using kqueue on BSD-like systems or poll/ppoll elsewhere.

## Important APIs/Data Structures
Key types are `MainLoopPosix`, nested `RunImpl`, `GlobalSignalInfo`, `SignalInfo`, and RAII read/signal handles created by the base class. Important methods include `RegisterReadObject`, `RegisterSignal`, `UnregisterReadObject`, `UnregisterSignal`, `Run`, `ProcessReadObject`, `ProcessSignals`, `ProcessSignal`, and `Interrupt`.

## Control Flow
Construction creates an interrupt pipe, makes its write end nonblocking, and registers the read end as a wakeup source. `Run` repeatedly polls, processes read events, checks signal flags, clears the interrupting flag, and runs pending callbacks. Signal registration installs a `sigaction` handler that sets a global flag and writes to the interrupt pipe; actual callbacks run later in normal loop context. `RunImpl` builds kevent or poll descriptors from `m_read_fds` each iteration.

## Dependencies
Depends on LLDB `MainLoopBase`, `Pipe`, `IOObject`, `Status`, logging, LLVM errno helpers, POSIX signal APIs, `fcntl`, and either `sys/event.h` or `poll`/`ppoll`.

## Integration Points
Used by socket accept loops, process monitoring, platform services, and other host-side asynchronous work. `DomainSocket::Accept` and similar facilities register IO objects into this loop.

## Risks
Signal handling relies on global per-signal state and a pipe write from the handler; pipe-full `EAGAIN` is tolerated but signal delivery coalesces. Registering the same fd twice is rejected. kqueue path limits returned events to a small fixed output array per poll iteration. Signal mask restoration must match the state captured at registration.

## Test/Build Signals
Tests should cover read callback dispatch, duplicate registration errors, signal callback registration/unregistration, interrupt wakeups, callback scheduling, and terminate requests. Build signals vary by `HAVE_SYS_EVENT_H`, `HAVE_PPOLL`, and POSIX signal support.
