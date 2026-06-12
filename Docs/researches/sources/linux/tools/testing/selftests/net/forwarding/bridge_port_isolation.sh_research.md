# Research: sources/linux/tools/testing/selftests/net/forwarding/bridge_port_isolation.sh

## Purpose
This selftest validates bridge port isolation. It confirms isolated ports cannot communicate or receive flooded unknown unicast from each other, while a non-isolated port can still communicate with an isolated one.

## Important APIs and Data Structures
The topology uses three host/switch-port pairs on `br0`: `swp1` and `swp2` are configured `isolated on`, while `swp3` is `isolated off`. The tests are `ping_ipv4`, `ping_ipv6`, and `flooding`. Key APIs are `ip link set dev ... type bridge_slave isolated`, `ping_do`, `ping6_do`, and `flood_test_do`.

## Control Flow
`setup_prepare` creates three hosts with IPv4 and IPv6 addresses, enslaves all switch ports to `br0`, sets isolation flags, and brings links up. IPv4 and IPv6 tests first assert that `h1` to `h2` fails because both ingress/egress ports are isolated, then assert that `h3` to `h2` succeeds because `swp3` is not isolated. The flooding test sends unknown-unicast traffic and expects no flood from isolated-to-isolated but normal flood from non-isolated to isolated.

## Dependencies
It sources `lib.sh`, sets `CHECK_TC=yes`, and depends on bridge slave isolation support, ping helpers, and flood-test helpers that use packet generation and traffic-control observations.

## Integration Points
The test covers bridge slave link attributes and forwarding restrictions that interact with regular L2 learning and flooding.

## Risks
Drivers with hardware offload must implement isolation consistently with the software bridge. Flooding checks can be sensitive to stale FDB entries or previous learning.

## Test/Build Signals
Passing means bridge port isolation blocks isolated-to-isolated unicast and unknown-unicast flooding while preserving connectivity through non-isolated ports.
