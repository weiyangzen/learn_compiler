# Research: sources/linux/tools/testing/selftests/wireguard/netns.sh

## Purpose
This Bash integration test validates WireGuard behavior across Linux network namespaces using a multi-namespace topology, peer configuration changes, routing scenarios, NAT, roaming, policy routing, keepalives, and namespace lifetime edge cases.

## Important APIs/Data Structures
The script creates `netns0`, `netns1`, and `netns2`, helper wrappers `n0/n1/n2` and `ip0/ip1/ip2`, generated WireGuard keys, peer configuration helpers, and test routines grouped under `tests()`. It uses `wg`, `ip`, `iperf3`, `ncat`, `nft`, `conntrack`, `ping`, `ss`, and sysctl/proc knobs.

## Control Flow
Setup creates namespaces, configures WireGuard interfaces, assigns addresses, and prepares cleanup traps. The core `tests()` routine runs traffic checks over IPv4 and IPv6, changes endpoints and keys, tests nested WireGuard, routing loops, NAT, marks, default-route policy routing, source-address route stickiness, persistent keepalives, large netlink/IPC responses, and namespace teardown behavior.

## Dependencies
It requires root privileges, namespace support, WireGuard kernel support and userspace tooling, iproute2, nftables/conntrack tools for NAT portions, and traffic generators.

## Integration Points
This is a self-contained WireGuard selftest script that exercises both netlink configuration and data-plane behavior through standard networking tools.

## Risks
The script manipulates global sysctls such as message cost and creates temporary namespaces/routes; cleanup correctness is important. Some failures may reflect missing optional tools or kernel config rather than protocol regressions.

## Test/Build Signals
The script logs each command with namespace labels and exits on unexpected command failure due to strict shell settings. Successful traffic, expected failures, and cleanup completion are the primary signals.
