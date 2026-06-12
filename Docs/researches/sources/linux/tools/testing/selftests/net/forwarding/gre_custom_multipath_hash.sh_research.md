# Research: sources/linux/tools/testing/selftests/net/forwarding/gre_custom_multipath_hash.sh

## Purpose
This selftest validates custom multipath hashing for IPv4 GRE underlay routes carrying IPv4 and IPv6 overlay traffic. It confirms inner packet fields can drive ECMP selection when the IPv4 custom hash policy is enabled.

## Important APIs and Data Structures
The topology has four switch roles and two hosts. GRE tunnel endpoints `g1` and `g2` are built over IPv4, while SW2/SW3 provide two VLAN-separated underlay paths observed by `tc` filters on `$ul32` for VLAN IDs 111 and 222. `custom_hash_test` compares counter deltas and expects `balanced` or `unbalanced`. Field masks include inner source/destination IP, inner flow label, and inner UDP ports.

## Control Flow
Setup creates overlay host links, IPv4 GRE tunnels, underlay VLAN links, multipath routes between GRE endpoint addresses, and `tc flower` counters. Ping tests validate IPv4 and IPv6 overlay reachability. `custom_hash` sets `net.ipv4.fib_multipath_hash_policy=3`, then `custom_hash_v4` and `custom_hash_v6` vary inner fields while changing `net.ipv4.fib_multipath_hash_fields`. Each run sends traffic and checks distribution across the two underlay VLAN paths.

## Dependencies
It sources `lib.sh` and requires GRE tunnels, VRFs, VLANs, `tc`, mausezahn, `bc`, sysctl helpers, and link setup helpers.

## Integration Points
It combines tunnel encapsulation with FIB multipath hashing and complements non-tunnel and IPv6-GRE variants.

## Risks
Counter-based distribution can be noisy. The script raises neighbor GC thresholds for varied destination tests but still depends on stable neighbor and route state. Inner-field hash behavior is kernel-version sensitive.

## Test/Build Signals
Passing indicates IPv4 GRE underlay ECMP can hash on configured inner IPv4/IPv6 packet fields.
