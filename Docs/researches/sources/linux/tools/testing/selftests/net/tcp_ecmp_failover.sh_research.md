# Research: sources/linux/tools/testing/selftests/net/tcp_ecmp_failover.sh

## Purpose
This shell selftest verifies that an established TCP flow using an ECMP route fails over to the remaining nexthop after carrier loss on the active route device. It runs the scenario for IPv4 and IPv6.

## Important APIs/Data Structures
- `setup_server()` creates a server namespace dummy endpoint, addresses two server veth links, and adds ECMP routes back to the client dummy address.
- `setup_client()` mirrors the client side, adds ECMP routes to the server, raises `tcp_retries1`, and enables `ignore_routes_with_linkdown`.
- `tcp_ecmp_failover()` starts `socat` sender/receiver, uses `tcpdump_*` helpers to determine the active server link, brings that link down, and checks traffic moves to the other link.
- `test_ipv4()` and `test_ipv6()` build, run, log, and clean up each address-family case.

## Control Flow
The script sources `forwarding/lib.sh`, requires `socat` and `tcpdump`, and installs cleanup on exit. For each address family it creates client and server namespaces connected by two veth pairs, configures ECMP host routes, starts a TCP listener and a continuous `/dev/zero` client stream, samples packet counts on both server links, drops the active link, samples the backup link, and fails if fewer than 1000 packets arrive after failover.

## Dependencies
Runtime dependencies include root privileges through the forwarding library, network namespaces, veth, dummy devices, IPv4/IPv6 routing, `socat`, `tcpdump`, `iproute2`, and sysctls for TCP retry and linkdown route selection. The script disables `jq` and `mausezahn` requirements because it does not use them directly.

## Integration Points
The test uses common forwarding-library helpers such as `setup_ns`, `cleanup_all_ns`, `tcpdump_start`, `tcpdump_stop`, `tcpdump_show`, `tcpdump_cleanup`, `log_test`, and `require_command`. It targets kernel route cache invalidation through `NETDEV_CHANGE`, `RTNH_F_LINKDOWN`, and TCP `sk_dst_check()` behavior.

## Risks
The test is timing-sensitive: it uses sleeps to allow the server to listen, accumulate packets, and capture post-failover traffic. ECMP hashing must pick one of the two links clearly enough for the packet-count comparison. Background `socat` processes are killed with `-9`, so cleanup must run reliably.

## Test/Build Signals
There is no compile step. Passing output logs `TCP IPv4 failover` and `TCP IPv6 failover` as successful via the forwarding library. Failure is signaled by `RET=$ksft_fail` when post-failover packet count on the remaining link is below 1000.
