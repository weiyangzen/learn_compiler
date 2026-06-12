# Research: sources/linux/tools/testing/selftests/net/forwarding/vxlan_bridge_1q_mc_ul.sh

## Purpose
Tests VXLAN multicast underlay behavior for a VLAN-aware bridge. It validates IPv4 and IPv6 multicast-group flooding with and without multicast routing, FDB-selected destinations, OIF-zero lookup cases, and receive-side ping behavior.

## Important APIs/data structures
Key functions are `install_capture`, `switch_create`, `vx_create`, `vx10_create`, `vx20_create`, `ns_init_common`, `adf_install_sg`, `adf_install_starg`, `do_test`, `ipv4_do_test_rx`, and the many `ipv4_*`/`ipv6_*` scenario functions. Data structures include multicast groups `GROUP4`/`GROUP6`, dummy interface `IPMR`, `br1`, `vx10`, `vx20`, namespace VTEPs, `mc_cli` routes, and deferred cleanup helpers.

## Control flow
`setup_prepare` creates three host/switch-facing areas and two remote namespaces. Each scenario installs multicast routing or FDB state, creates the relevant VXLAN device, sends test packets or pings, then checks capture counters on H2 and H3.

## Dependencies
The script sources `lib.sh` and uses `adf_*` deferred-cleanup helpers, `mc_cli`, `tc`, `$MZ`, `bridge`, `ip`, `ping_do`, `ping6_do`, and VRF/forwarding harness setup.

## Integration points
It exercises VXLAN `mcroute`, multicast route daemon integration, bridge FDB `dst`/`via` syntax, IPv4 and IPv6 group forwarding, and TX/RX device separation cases.

## Risks
Multicast routing state is complex and order-sensitive. OIF-zero cases are especially sensitive to FIB selection, so the script adds deterministic local multicast routes for IPv6. Missing `mc_cli` support or multicast daemon setup will skip or fail scenarios.

## Test/build signals
Signals are exact packet counter deltas on H2/H3 ingress filters and ping success/failure expectations. Logs use `VXLAN MC flood ...` labels for each scenario.
