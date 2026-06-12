# Research: sources/llvm-project/lldb/unittests/debugserver/RNBSocketTest.cpp

## Purpose
Exercises debugserver RNBSocket listen and connect paths over IPv4, IPv6, and wildcard addresses.

## Important APIs/Data Structures
RNBSocket::Listen, Connect, Read, Write, rnb_success, Socket::TcpConnect, Socket::TcpListen, TCPSocket::GetLocalPortNumber, SocketAddress::GetAddressInfo, HostSupportsIPv4/IPv6.

## Control Flow
Listen tests start RNBSocket with a callback that forks a child client, exchange hello/goodbye messages, and wait for clean child exit. Connect tests create an LLDB listening socket, fork an accept-side child, and drive RNBSocket as client.

## Dependencies
Depends on debugserver RNBSocket/RNBDefs, LLDB Host Socket APIs, TestingSupport socket utilities, POSIX fork/wait/unistd/arpa headers, LLVM error matchers, and gtest.

## Integration Points
Covers the socket transport layer shared by debugserver remote communication paths and LLDB host socket abstractions.

## Risks
Network availability, IPv6 interface state, fork behavior, and timeouts can make tests platform-sensitive. The tests skip or return when TCP/address support is unavailable.

## Test/Build Signals
Runtime gtests verify successful message exchange and child process exit status across listen/connect modes.
