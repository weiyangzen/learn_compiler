# Research: sources/linux/tools/testing/selftests/net/ip_local_port_range.c

## Purpose
This kselftest validates the per-socket `IP_LOCAL_PORT_RANGE` option for IPv4 and IPv6 TCP, UDP, SCTP, and MPTCP sockets.

## Important APIs and Data Structures
Helpers pack and unpack the 32-bit low/high port range, discover `SO_DOMAIN`, bind a socket to loopback port zero, read the assigned local port, and get the current socket range. Fixture variants cover IPv4/IPv6 with stream, datagram, SCTP, and MPTCP protocols. The file uses `IP_BIND_ADDRESS_NO_PORT` for late-bind behavior and marks SCTP late-bind cases as expected failures.

## Control Flow
Each fixture variant runs tests for invalid option lengths/ranges, ranges outside the namespace ephemeral range, single-port effective ranges, exhaustion of an eight-port range, late binding during `connect()`, and getsockopt behavior before setting, after setting, and after unsetting the range.

## Dependencies
It depends on `kselftest_harness.h`, socket support for the selected protocols, `IP_LOCAL_PORT_RANGE` UAPI value, loopback, and namespace sysctl setup performed by the shell wrapper.

## Integration Points
`ip_local_port_range.sh` enables MPTCP, sets the namespace ephemeral range to `40000 49999`, and executes this binary in a fresh namespace. The test exercises core IPv4 socket option handling across both IPv4 and IPv6 sockets.

## Risks
Protocol availability varies; SCTP or MPTCP missing in the kernel can affect fixture creation. The tests assume the namespace ephemeral range is exactly `40000..49999`; running the binary directly can produce false failures.

## Test/Build Signals
Build requires kernel headers and the kselftest harness. Runtime pass is the harness summary with no unexpected failures; invalid options should fail with `EINVAL`, exhausted ranges with `EADDRINUSE`, and SCTP late-bind variants are explicitly XFAIL.
