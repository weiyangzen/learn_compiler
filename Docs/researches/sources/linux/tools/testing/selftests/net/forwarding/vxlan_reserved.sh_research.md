# Research: sources/linux/tools/testing/selftests/net/forwarding/vxlan_reserved.sh

## Purpose
Tests VXLAN reserved-bit validation. It sends handcrafted VXLAN packets with reserved bits set and verifies which packets are accepted or counted as RX errors based on the device `reserved_bits` mask.

## Important APIs/data structures
Important functions include `vxlan_header_bytes`, `neg_bytes`, `vxlan_ping_do`, `vxlan_device_add`, `vxlan_all_reserved_bits`, `vxlan_ping_vanilla`, `vxlan_ping_reserved`, `__default_test_do`, `plain_test`, and `reserved_test`. The script uses `br1`, `vx1`, `h1`, `rp1/rp2`, and an ingress `tc` filter on H1 for decapsulated ICMP.

## Control flow
Setup creates a simple host-switch-router topology. Each test runs inside `in_defer_scope`, creates `vx1` with a different `reserved_bits` configuration, sends clean and mangled packets, checks decapsulation counters, and verifies RX error deltas.

## Dependencies
The script sources `lib.sh` and uses `adf_*` helpers, `ip`, `bridge`, `tc`, `$MZ`, `ipv4_to_bytes`, `tc_rule_stats_get`, and `link_stats_get`.

## Integration points
It directly targets kernel VXLAN header parsing and device configuration support for `reserved_bits`. It integrates raw packet generation with bridge forwarding and link error accounting.

## Risks
Reserved-bit indexing is hand-built across 64 bits, so off-by-one errors would change expected masks. The exact error count assumes 39 disallowed bits from `vxlan_all_reserved_bits`.

## Test/build signals
Pass criteria are exactly 10 clean packets accepted, the expected number of mangled packets accepted for allowed bits, and RX error deltas matching disallowed reserved-bit packets.
