# Research: sources/linux/tools/testing/selftests/net/forwarding/no_forwarding.sh

## Purpose
Checks that Linux bridges do not forward traffic when topology or VLAN membership should prevent forwarding, using standalone links, two separate bridges, and one bridge with two PVIDs.

## Important APIs/Data Structures
- `ALL_TESTS`: `standalone`, `two_bridges`, `one_bridge_two_pvids`
- functions: `send_non_ip`, `send_uc_ipv4`, `send_mc_ipv4`, `send_uc_ipv6`, `send_mc_ipv6`, `check_rcv`, `run_test`, `standalone`, `two_bridges`, `one_bridge_two_pvids`, `h1_create`, `h1_destroy`, `h2_create`, `h2_destroy`, `cleanup`, `setup_prepare`

## Control Flow
Traffic helpers generate non-IP, unicast IPv4, multicast IPv4, unicast IPv6, and multicast IPv6 frames; `run_test` installs tcpdump-like receive checks and verifies frames are not forwarded across isolated bridge arrangements. Scenario functions create the bridge/VLAN combinations and then destroy them.

## Dependencies
- sources `lib.sh`
- uses command/helper families `ip`, `bridge`, `vlan_`, `vrf_`, `simple_if_`, `ping_`, `$MZ`, `tcpdump`

## Integration Points
Integrates with the forwarding kselftest harness through `lib.sh` conventions: global interface role variables, `RET`/`EXIT_STATUS`, `log_test`, `check_err`/`check_fail`, `setup_wait`, and cleanup traps.

## Risks
Primary risks are stale topology assumptions, missing kernel/iproute2 feature support, timing-sensitive packet counters, and incomplete cleanup leaving VRFs, VLANs, tunnels, qdiscs, or namespaces behind for later tests.

## Test/Build Signals
Success means receive checks observe no unexpected forwarding for each traffic class and scenario.
