# Research: sources/linux/tools/testing/selftests/net/forwarding/ipip_lib.sh

## Purpose
Provides shared IPv4 tunnel topology helpers for IP-in-IP/GRE forwarding selftests, covering flat and hierarchical VRF layouts, GRE device creation, host route setup, and MTU-change validation.

## Important APIs/Data Structures
- functions: `h1_create`, `h1_destroy`, `h2_create`, `h2_destroy`, `sw1_flat_create`, `sw1_flat_destroy`, `sw2_flat_create`, `sw2_flat_destroy`, `sw1_hierarchical_create`, `sw1_hierarchical_destroy`, `sw2_hierarchical_create`, `sw2_hierarchical_destroy`, `topo_mtu_change`, `test_mtu_change`
- shared topology addresses include `192.0.2.0/28`, `192.0.2.16/28`, tunnel endpoints `192.0.2.65/32` and `192.0.2.66/32`, and underlay VLAN addresses `192.0.2.129/28` and `192.0.2.130/28`

## Control Flow
Importers bind host/overlay/underlay interface globals, call host creation, then choose flat or hierarchical switch creation. Flat setup creates VLAN 111 underlay adjacencies and GRE devices directly in the relevant VRF context; hierarchical setup creates dummy underlay endpoints and enslaves GRE devices to overlay VRFs. Teardown reverses routes, tunnel devices, VLANs, dummy devices, and host addressing. `test_mtu_change` confirms a large ping fails before the topology MTU is raised and passes afterward.

## Dependencies
- uses command/helper families `ip`, `vlan_`, `simple_if_`, `tunnel_`, `ping_`
- relies on callers having sourced `lib.sh`; consumers pass tunnel type such as `gre` plus optional key attributes

## Integration Points
Used by the `ipip_*_gre*.sh` scenario scripts to avoid duplicating topology setup. It follows the global-variable style expected by the forwarding selftests.

## Risks
Primary risks are stale topology assumptions, missing kernel/iproute2 feature support, timing-sensitive packet counters, and incomplete cleanup leaving VRFs, VLANs, tunnels, qdiscs, or namespaces behind for later tests.

## Test/Build Signals
Passing signals are successful setup, nonzero expected packet counters or pings, `log_test` results without `check_err`/`check_fail`, and final `exit $EXIT_STATUS` equal to zero under kselftest.
