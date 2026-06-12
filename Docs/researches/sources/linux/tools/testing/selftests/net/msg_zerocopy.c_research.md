# Research: sources/linux/tools/testing/selftests/net/msg_zerocopy.c

## Purpose
`msg_zerocopy.c` is a kselftest traffic generator/receiver for Linux `MSG_ZEROCOPY` behavior across IPv4, IPv6, packet sockets, raw sockets, UDP, TCP, and RDS. It sends timed streams of payloads, optionally with zerocopy enabled, and validates completion notifications from the socket error queue or RDS control messages.

## Important APIs/Data Structures
The file centers on global `cfg_*` options parsed from CLI flags, `sockaddr_storage` source/destination addresses, a fixed `payload[IP_MAXPACKET]`, and counters for packets, bytes, expected completions, and observed completions. It uses `sendmsg`, `recvmsg(MSG_ERRQUEUE)`, `SO_ZEROCOPY`, `MSG_ZEROCOPY`, `sock_extended_err`, `SOL_RDS` zero-copy cookies, `PF_PACKET` `sockaddr_ll`, and manually built IPv4/IPv6 headers for raw and packet modes.

## Control Flow
`main()` parses options, maps the final test argument to socket family/type/protocol, and calls `do_test()`. `do_test()` initializes payload data, pins CPU affinity if requested, then dispatches to `do_tx()` or `do_rx()`. `do_tx()` constructs the relevant message layout, sends until the runtime expires, polls for writability, and drains completion notifications. `do_rx()` binds/listens when needed and repeatedly flushes TCP or datagram data while checking datagram payload integrity.

## Dependencies
It depends on libc socket APIs, Linux networking UAPI headers, RDS headers, and kernel support for the selected protocol. Some modes require privileges, configured interfaces, routable addresses, and kernel support for zerocopy notifications.

## Integration Points
`msg_zerocopy.sh` drives this binary in separate network namespaces. The binary is also suitable for manual sender/receiver pairs when both endpoints are configured with matching `-4`/`-6`, addresses, interface names, and protocol mode.

## Risks
The test is timing-sensitive and uses nonblocking sends, polling, and completion waiting; slow machines may miss late notifications. Raw, packet, and RDS modes have stricter privilege/kernel requirements. The expected zerocopy flag is validated through notification metadata, so kernel changes to copy fallback semantics can alter outcomes.

## Test/Build Signals
Successful runs print `tx=... txc=...` or `rx=...` summaries and return `0`. Failure paths call `error()` or set `exitcode` on mismatched zerocopy expectations. Build coverage is implied by the selftests build system compiling the C source into the `msg_zerocopy` executable used by the shell wrapper.
