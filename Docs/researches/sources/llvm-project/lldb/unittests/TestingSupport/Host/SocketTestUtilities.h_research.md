# Research: sources/llvm-project/lldb/unittests/TestingSupport/Host/SocketTestUtilities.h

## Purpose
This header declares LLDB socket test helpers for creating connected sockets and probing host socket capabilities.

## Important APIs/Data Structures
The key declarations are templated `CreateConnectedSockets`, `CreateTCPConnectedSockets`, optional `CreateDomainConnectedSockets`, `HostSupportsIPv4`, `HostSupportsIPv6`, optional `HostSupportsDomainSockets`, localhost mapping probes, and `GetLocalhostIP`.

## Control Flow
The header itself contains declarations only. Conditional compilation exposes domain-socket helpers when `LLDB_ENABLE_POSIX` is enabled.

## Dependencies
It includes LLDB `Socket`, `TCPSocket`, `UDPSocket`, optional POSIX `DomainSocket`, LLVM filesystem/path support, LLVM testing errors, and standard callback/thread headers.

## Integration Points
Tests include this header to allocate connected socket pairs or skip tests when the host lacks a required address family.

## Risks
The declarations expose GoogleTest-oriented behavior from the implementation, so they are test-only helpers. Platform feature macros determine which APIs are available.

## Test/Build Signals
Compilation failures usually indicate socket API signature changes, missing POSIX socket support, or mismatched implementation declarations.
