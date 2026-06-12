# Research: sources/linux/tools/testing/selftests/net/ipv6_force_forwarding.sh

## Purpose
This test verifies that per-interface IPv6 `force_forwarding` forwards packets even when global forwarding is disabled, while normal forwarding remains disabled without it.

## Important APIs and Data Structures
It uses three namespaces from `lib.sh`: sender `ns1`, router `ns2`, and receiver `ns3`. Two veth pairs form `ns1 <-> ns2 <-> ns3`. The router sysctls under `/proc/sys/net/ipv6/conf/<if>/force_forwarding` are the main test controls.

## Control Flow
`setup_test()` creates namespaces, links, IPv6 addresses, routes, and disables global forwarding on the router. `test_force_forwarding()` first checks whether the sysctl exists and skips if not. It verifies ping failure with force forwarding disabled on both router interfaces, then enables it on both and expects ping success.

## Dependencies
It depends on bash, `lib.sh`, iproute2, ping, IPv6, namespace privileges, and a kernel exposing per-interface `force_forwarding`.

## Integration Points
The test targets IPv6 forwarding sysctl behavior in the network stack and uses shared selftest namespace helpers for lifecycle management.

## Risks
The test uses a single ping for each assertion, so transient neighbor discovery or timing issues can cause false failures. It skips only when the sysctl is missing, not for other setup limitations.

## Test/Build Signals
No build step exists. Output is `OK`, `SKIP`, or `FAIL`; return code is zero for pass, `ksft_skip` for unavailable feature, and one for behavior failure.
