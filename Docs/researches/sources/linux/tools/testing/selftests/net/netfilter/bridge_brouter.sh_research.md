# Research: sources/linux/tools/testing/selftests/net/netfilter/bridge_brouter.sh

## Purpose
`bridge_brouter.sh` verifies bridge brouting: selected packets arriving on a bridge port are redirected to the IP routing path instead of normal bridge forwarding.

## Important APIs/Data Structures
The topology is `ns1 <-> nsbr:br0 <-> ns2` using two veth ports. The test uses `ebtables -t broute` redirect/drop rules, bridge filter rules, per-interface IPv4 forwarding sysctls, and ping as the traffic probe.

## Control Flow
The script checks `ebtables`, creates namespaces and bridge topology, verifies baseline bridged connectivity, then `test_ebtables_broute()` adds a broute redirect rule. It first confirms ping fails with IP forwarding off, then enables forwarding and confirms routed connectivity, flushes broute and confirms bridged connectivity, drops ICMP in bridge forward, and finally re-enables broute to confirm routed traffic bypasses bridge forward drop.

## Dependencies
It requires root privileges, `ip`, `ping`, bridge/veth support, and legacy `ebtables` broute/filter functionality.

## Integration Points
The test exercises the boundary between bridge L2 forwarding and IPv4 routing inside `nsbr`.

## Risks
It depends on legacy ebtables behavior and redirect semantics rewriting destination MAC to the bridge. Environments using nft-only bridge tooling may not have suitable `ebtables` support.

## Test/Build Signals
Success prints two `PASS:` lines for active broute connectivity cases and exits `0`. Unexpected ping success/failure prints `ERROR:` and exits nonzero or kselftest skip when setup is unsupported.
