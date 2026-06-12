# Research: sources/linux/tools/testing/selftests/net/forwarding/vxlan_bridge_1d.sh

## Purpose
Tests IPv4 VXLAN bridging over an 802.1d bridge with one VXLAN device and two remote software VTEP namespaces. It covers reachability, flooding, static unicast FDB steering, TTL/TOS/ECN handling, reconfiguration order, and VXLAN learning/ageing.

## Important APIs/data structures
Major functions include `switch_create`, `vrp2_create`, `ns_init_common`, `reapply_config`, `vxlan_flood_test`, `vxlan_fdb_add_del`, `vxlan_ping_test`, `test_ttl`, `test_tos`, `test_ecn_encap`, `test_ecn_decap`, and `test_learning`. The script uses `br1`, `vx1`, namespace bridges `br2`, veth pairs `v1/v2` and `v3/v4`, FDB flood entries, `tc` clsact filters, and mausezahn payloads.

## Control flow
`setup_prepare` creates local hosts, the local switch, router-facing interfaces, two remote namespaces, and records MAC addresses. `test_all` logs the selected `VXPORT` and runs `ALL_TESTS`, including a second pass after `reapply_config`.

## Dependencies
The script sources `lib.sh` and relies on `ip`, `bridge`, `tc`, `$MZ`, `ping_do`, `ping_test`, `payload_template_calc_checksum`, `tc_rule_stats_get`, and link statistics helpers.

## Integration points
It validates bridge and VXLAN behavior through both software namespaces and possible hardware offload. The `VXPORT` environment variable is exported so wrappers can test nondefault UDP ports.

## Risks
Long learning and ageing tests sleep up to 60 seconds and are sensitive to background traffic. ECN decapsulation uses handcrafted packet bytes, so checksum or header layout mistakes can cause false failures unrelated to VXLAN logic.

## Test/build signals
Signals include exact `tc` counter deltas for flood/unicast paths, ping success, `link_stats_rx_errors_get` for invalid ECN decapsulation, and FDB entries appearing, disappearing, or ageing as expected.
