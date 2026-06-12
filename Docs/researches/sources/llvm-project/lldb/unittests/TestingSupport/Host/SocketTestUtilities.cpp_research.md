# Research: sources/llvm-project/lldb/unittests/TestingSupport/Host/SocketTestUtilities.cpp

## Purpose
This implementation provides socket-pair creation helpers and host capability probes for LLDB socket unit tests.

## Important APIs/Data Structures
The templated `CreateConnectedSockets` listens with a socket type, connects a peer, accepts the connection, and returns two valid sockets. Other APIs include `CreateTCPConnectedSockets`, optional `CreateDomainConnectedSockets`, `HostSupportsIPv4`, `HostSupportsIPv6`, localhost-family probes, `GetLocalhostIP`, and optional `HostSupportsDomainSockets`.

## Control Flow
Socket creation asserts every setup step with GoogleTest. Capability checks attempt a canary listen and treat address-family, address-availability, and permission errors as skip signals while warning for other errors.

## Dependencies
The file depends on `SocketTestUtilities.h`, LLDB host configuration, `StreamString`, platform socket headers, LLVM error handling, and GoogleTest logging.

## Integration Points
It supports LLDB host/socket tests that need connected TCP or domain sockets and conditional skips based on network stack support.

## Risks
The helper uses real local sockets and one-second accept timeouts, so environmental restrictions can affect tests. Domain socket cleanup assumes POSIX path behavior.

## Test/Build Signals
Failures point to host socket initialization, listen/connect/accept behavior, address resolution, or platform capability detection.
