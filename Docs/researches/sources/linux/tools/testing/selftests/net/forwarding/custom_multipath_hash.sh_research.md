# Research: sources/linux/tools/testing/selftests/net/forwarding/custom_multipath_hash.sh

## Purpose
This selftest validates custom IPv4 and IPv6 ECMP hash field selection without tunnels. It checks that traffic balances only when the packet field enabled in `fib_multipath_hash_fields` varies.

## Important APIs and Data Structures
The topology has two hosts and two routed switches joined by two equal-cost paths. `custom_hash_test` measures TX packets on `$rp11` and `$rp12`, computes percentage imbalance using `bc`, and compares it with expected `balanced` or `unbalanced`. Packet generators vary source/destination IPs, UDP ports, or IPv6 flow labels. `custom_hash_v4` and `custom_hash_v6` manipulate `net.ipv4.fib_multipath_hash_policy`, `net.ipv6.fib_multipath_hash_policy`, and hash field masks.

## Control Flow
Setup maps eight interfaces, creates host VRFs, configures routed point-to-point links, installs IPv4 and IPv6 multipath routes in both switch VRFs, and enables forwarding. Ping tests validate reachability. `custom_hash` sets custom hash policy, changes one field mask at a time, sends many flows with either that field varied or another field varied, and verifies distribution over the two paths.

## Dependencies
It sources `lib.sh` and depends on VRFs, route nexthop support, sysctl save/restore helpers, mausezahn, ping6 flow-label support, `bc`, and link statistics.

## Integration Points
The script directly targets FIB multipath hashing sysctls and route selection, providing a baseline for the GRE custom-hash tunnel variants.

## Risks
Distribution thresholds assume enough packets and stable per-link counters. Neighbor table limits are raised for varied destination tests, but constrained systems may still affect results.

## Test/Build Signals
Passing indicates custom hash field masks for source/destination addresses, ports, and IPv6 flow labels drive ECMP selection as expected.
