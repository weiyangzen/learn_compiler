# Research: sources/linux/tools/testing/selftests/net/hsr/prp_ping.sh

## Purpose
Tests basic PRP connectivity between two nodes connected by two redundant LAN links, with optional VLAN-over-PRP coverage.

## Important APIs/data structures
Important functions are `setup_prp_interfaces`, `setup_vlan_interfaces`, `do_ping_tests`, `run_ping_tests`, and `run_vlan_ping_tests`. It creates namespaces `node1` and `node2`, veth pairs `vethA` and `vethB`, PRP devices `prp1`/`prp2` using `type hsr proto 1`, and IPv4/IPv6 addresses.

## Control flow
The script parses `-4`, checks prerequisites, creates two namespaces, builds PRP interfaces, runs base pings, and conditionally adds VLAN ID 2 interfaces for another ping pass.

## Dependencies
It sources `hsr_common.sh` and uses `ip`, `ethtool`, namespace support, `ping`, and the kernel HSR driver in PRP mode.

## Integration points
It is the focused PRP smoke test in the HSR selftest directory and shares validation logic with HSR scripts through `hsr_common.sh`.

## Risks
Like `hsr_ping.sh`, VLAN support detection uses `ip net exec` and parses `ethtool -k` output. IPv6 tests are skipped only through the shared `ipv6` variable.

## Test/build signals
Short and long pings must pass for IPv4 and, unless disabled, IPv6. VLAN pings are expected when PRP devices are not VLAN-challenged. The script exits with `ret`.
