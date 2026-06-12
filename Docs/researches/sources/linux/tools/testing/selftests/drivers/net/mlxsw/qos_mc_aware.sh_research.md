# Research: sources/linux/tools/testing/selftests/drivers/net/mlxsw/qos_mc_aware.sh

## Purpose
Tests mlxsw multicast-aware mode by measuring unicast throughput under multicast overload and multicast responsiveness under unicast overload.

## Important APIs and Data Structures
Builds two bridged domains, one multicast/untagged and one VLAN 111 unicast with priority 1, shapes `swp3`, and uses `qos_lib.sh` `measure_rate`. Tests are `test_mc_aware` and `test_uc_aware`.

## Control Flow
Setup raises MTUs, creates bridges/VLANs, maps all priorities to one qdisc band on the bottleneck, and configures devlink buffer thresholds. The first test measures UC-only throughput, starts broadcast flood, measures UC+MC throughput and expects controlled degradation. The second runs UC traffic and sends broadcast ARP probes, expecting all replies.

## Dependencies
Sources `lib.sh`, `devlink_lib.sh`, and `qos_lib.sh`; uses mausezahn, arping, tc TBF/prio qdiscs, devlink pool helpers, VLAN QoS maps, ethtool counters, and `bc`.

## Integration Points
Integrates mlxsw MC-aware congestion handling with QoS counters and buffer pool configuration.

## Risks
Throughput thresholds assume stable traffic generation and a 1 Gbit bottleneck. Broadcast ARP responsiveness can be noisy. The test depends on large MTUs and per-priority counters.

## Test/Build Signals
Signals are UC degradation between 15% and 25% under MC load, all ARP probes passing under UC load, and successful baseline ping. Requires six interfaces.
