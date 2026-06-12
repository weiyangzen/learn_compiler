# Research: sources/linux/tools/testing/selftests/drivers/net/mlxsw/qos_ets_strict.sh

## Purpose
Tests strict ETS scheduling on mlxsw by competing low-priority and high-priority streams over a shaped egress bottleneck.

## Important APIs and Data Structures
Creates VLANs 111 and 222, maps PCP to priorities 1 and 2, configures `lldptool` ETS up2tc and strict TSA on `swp3`, and uses `qos_lib.sh` `measure_rate`. Test `test_ets_strict` compares standalone and contended rates.

## Control Flow
Setup builds two bridges feeding a shared `swp3` bottleneck, raises MTUs, configures devlink buffer pools and thresholds, and shapes `swp3` to 1 Gbit. The test measures high-priority traffic alone, low-priority alone, then high while low is already running; strict priority passes if high-priority throughput remains close to its standalone value.

## Dependencies
Sources `lib.sh`, `devlink_lib.sh`, and local `qos_lib.sh`; uses `lldptool`, `tc tbf`, VLAN egress-qos-map, devlink buffer helpers, mausezahn traffic helpers, and `bc`.

## Integration Points
Integrates DCB ETS configuration, mlxsw scheduler offload, buffer pool setup, and per-priority ethtool counters.

## Risks
Throughput tests are timing-sensitive and require links faster than the shaped egress. lldpad availability is required. Rate thresholds use broad percentages but can still fail on unstable traffic generation.

## Test/Build Signals
Pass signals are successful pings and measured high-priority egress rate not degraded below threshold under low-priority load. Requires six interfaces and DCB tooling.
