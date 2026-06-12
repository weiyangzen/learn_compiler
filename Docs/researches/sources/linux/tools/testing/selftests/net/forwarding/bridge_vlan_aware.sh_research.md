# Research: sources/linux/tools/testing/selftests/net/forwarding/bridge_vlan_aware.sh

## Purpose
This selftest validates common forwarding behavior on a VLAN-aware bridge. It covers IPv4/IPv6 reachability, FDB learning, flooding, VLAN deletion, externally learned FDB entries, non-802.1Q TPID handling, 802.1p VID 0 acceptance, and dropping untagged traffic when no PVID exists.

## Important APIs and Data Structures
The topology uses two hosts attached to `br0` with `vlan_filtering 1`, low ageing time, and multicast snooping disabled. Tests are listed in `ALL_TESTS`: `ping_ipv4`, `ping_ipv6`, `learning`, `flooding`, `vlan_deletion`, `extern_learn`, `other_tpid`, `8021p`, and `drop_untagged`. The file uses `bridge vlan`, `bridge fdb`, `tc flower`, `ethtool`, `$MZ`, and `jq`.

## Control Flow
Setup initializes hosts, creates a VLAN-aware bridge, and attaches two ports. Basic tests delegate to library ping, learning, and flood helpers. `vlan_deletion` adds and removes VID 10 to ensure the default PVID remains usable. `extern_learn` verifies an externally learned FDB entry does not age out and can roam. `other_tpid` sends 802.1ad plus 802.1Q-tagged frames and confirms the bridge treats them as untagged under 802.1Q protocol. `8021p` and `drop_untagged` exercise VID 0 and missing-PVID behavior.

## Dependencies
It sources `lib.sh`, sets `CHECK_TC=yes`, and needs `tc`, `jq`, `ethtool`, mausezahn, and VLAN bridge support.

## Integration Points
The test integrates bridge VLAN filtering, FDB learning, traffic-control packet observation, and host-facing VLAN acceptance policy.

## Risks
Packet-format tests are sensitive to NIC VLAN stripping/filtering, so the script disables VLAN filters on `h2` for one path. Timing around FDB aging and traffic counters can affect reliability.

## Test/Build Signals
Passing means VLAN-aware bridge forwarding and tag classification match kernel bridge semantics for default PVID, VID 0, and externally learned FDB entries.
