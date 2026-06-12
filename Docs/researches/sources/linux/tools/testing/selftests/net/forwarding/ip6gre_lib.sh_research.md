# Research: sources/linux/tools/testing/selftests/net/forwarding/ip6gre_lib.sh

## Purpose
Provides the shared IPv6 GRE/IP-in-IP tunnel topology library for flat and hierarchical forwarding selftests, including host setup, switch-side tunnel creation, traffic generation, MTU mutation, and tunnel endpoint-change helpers.

## Important APIs/Data Structures
- functions: `h1_create`, `h1_destroy`, `h2_create`, `h2_destroy`, `sw1_flat_create`, `sw1_flat_destroy`, `sw2_flat_create`, `sw2_flat_destroy`, `sw1_hierarchical_create`, `sw1_hierarchical_destroy`, `sw2_hierarchical_create`, `sw2_hierarchical_destroy`, `test_traffic_ip4ip6`, `test_traffic_ip6ip6`, `topo_mtu_change`, `test_mtu_change`, `topo_flat_remote_change`, `flat_remote_change`
- global tunnel devices `g1a`/`g2a`, VLAN ID `111`, tunnel endpoint prefixes `2001:db8:3::/64`, and overlay host prefixes `198.51.100.0/24`, `203.0.113.0/24`, `2001:db8:1::/64`, `2001:db8:2::/64`

## Control Flow
Importers set global role variables (`h1`, `ol1`, `ul1`, `ul2`, `ol2`, `h2`) and call host and switch create helpers. Flat helpers place overlay and underlay in the same VRF, while hierarchical helpers add dummy tunnel endpoints in underlay VRFs and enslave GRE devices to overlay VRFs. Traffic helpers install `tc flower` counters, send mausezahn IPv4 or IPv6 packets through H1, check encapsulation/decapsulation counters, and remove qdiscs. Remote-change helpers rewrite `ip6gre` local/remote addresses and routes for retesting.

## Dependencies
- sources `lib.sh`, `tc_common.sh`
- uses command/helper families `ip`, `tc`, `vlan_`, `simple_if_`, `tunnel_`, `$MZ`
- requires `tc_common.sh` counter helpers and `lib.sh` interface/VRF/VLAN/tunnel helpers

## Integration Points
Scenario scripts source this file after `lib.sh` and pass optional `key`, `ikey`, or `okey` arguments through to `tunnel_create`. The library assumes callers own setup/cleanup ordering and `RET` reporting.

## Risks
Primary risks are stale topology assumptions, missing kernel/iproute2 feature support, timing-sensitive packet counters, and incomplete cleanup leaving VRFs, VLANs, tunnels, qdiscs, or namespaces behind for later tests.

## Test/Build Signals
Passing signals are successful setup, nonzero expected packet counters or pings, `log_test` results without `check_err`/`check_fail`, and final `exit $EXIT_STATUS` equal to zero under kselftest.
