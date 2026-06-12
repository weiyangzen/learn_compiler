# Research: sources/linux/tools/testing/selftests/net/hsr/hsr_ping.sh

## Purpose
Tests basic HSRv0 and HSRv1 connectivity in a three-node ring, including optional VLAN subinterfaces when the HSR devices are not VLAN-challenged.

## Important APIs/data structures
Important functions are `do_ping_tests`, `setup_hsr_interfaces`, `setup_vlan_interfaces`, `run_ping_tests`, and `run_vlan_tests`. It creates namespaces `ns1`, `ns2`, `ns3`, HSR devices `hsr1`/`hsr2`/`hsr3`, veth links, IPv4 `100.64.*` addresses, and IPv6 `dead:beef:*` addresses.

## Control flow
After option parsing, the script checks prerequisites, sets cleanup trap, runs setup and ping tests for HSRv0, recreates namespaces, and repeats for HSRv1. VLAN tests run only if `ethtool -k` reports suitable support.

## Dependencies
It sources `hsr_common.sh` and uses `ip`, `ethtool`, debugfs node table paths under `/sys/kernel/debug/hsr`, `ping`, and namespace support.

## Integration points
The script integrates HSR netdevice creation with kselftest namespace setup and shared ping helpers. It exercises both base HSR and VLAN-over-HSR behavior.

## Risks
The node-table merge wait depends on debugfs availability and exact node table contents. VLAN support detection uses `ip net exec` spelling present in the file, which may be fragile if the command alias is not accepted.

## Test/build signals
Expected signals are successful short and long pings among all three nodes, no duplicates in long pings, and optional VLAN ping success. Exit status is `ret`.
