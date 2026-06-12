# Research: sources/linux/tools/testing/selftests/net/ipv6_fragmentation.c

## Purpose
This selftest checks for an IPv6 UDP fragmentation regression where a packet larger than loopback MTU incorrectly fails with `EMSGSIZE` instead of being fragmented and sent.

## Important APIs and Data Structures
Constants set loopback MTU to `1500` and payload size to `8192`. `setup()` unshares a network namespace, sets `lo` MTU via `SIOCSIFMTU`, and brings `lo` up. `main()` sends an 8192-byte UDP message to `::1` port 9 using `sendmsg()`.

## Control Flow
The program prints a start message, prepares the namespace and loopback interface, opens an IPv6 datagram socket, retries `sendmsg()` if the interface is not ready and returns `EADDRNOTAVAIL`, then asserts that the returned byte count equals the full payload size.

## Dependencies
It depends on namespace privileges, IPv6 loopback, ioctl network-interface control, UDP sockets, and kselftest exit constants.

## Integration Points
This is a standalone regression selftest for IPv6 corking/fragmentation behavior on loopback and does not use a shell wrapper.

## Risks
The retry loop only handles `EADDRNOTAVAIL`; other transient errors fail immediately. It validates syscall behavior, not actual receipt at the discard port.

## Test/Build Signals
Build requires standard socket headers and `kselftest.h`. Success prints `[PASS] sendmsg() returned 8192` and exits `KSFT_PASS`; failure exits `KSFT_FAIL` through `error()`.
