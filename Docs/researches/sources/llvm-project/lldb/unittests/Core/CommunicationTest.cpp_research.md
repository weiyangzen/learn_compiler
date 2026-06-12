# Research: sources/llvm-project/lldb/unittests/Core/CommunicationTest.cpp

## Purpose
Tests LLDB communication reads, read-thread synchronization, disconnected/no-connection behavior, and POSIX partial-write handling.

## Important APIs/data structures
Uses `Communication`, `ThreadedCommunication`, `ConnectionFileDescriptor`, `Socket::CreatePair`, `Pipe`, `Status`, and helper `CommunicationReadTest`.

## Control flow
The shared read test writes bytes through one socket, reads through `ThreadedCommunication` with and without a read thread, checks timeout behavior, EOF after close, disconnect status, and no-connection status. A separate synchronization test closes the write side while synchronizing with the read thread. POSIX builds also test `WriteAll` against a nonblocking pipe while a reader drains data.

## Dependencies
Depends on socket, pipe, connection, host config, subsystem initialization for `Socket`, LLVM expected/error test helpers, C++ threads, and gtest.

## Integration points
Integrated into `LLDBCoreTests` and covers the transport layer used by processes, remote protocols, and command IO.

## Risks
Timing-sensitive reads use short timeouts and could be flaky on overloaded systems. POSIX-only coverage leaves `WriteAll` untested on non-POSIX hosts.

## Test/build signals
Runtime signals are correct byte counts, connection statuses, and error states. Build signal depends on platform feature macro `LLDB_ENABLE_POSIX` for the pipe test.
