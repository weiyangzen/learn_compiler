# Research: sources/linux/tools/testing/selftests/net/udpgro_fwd.sh

## Purpose
`udpgro_fwd.sh` validates UDP GRO forwarding and fraglist behavior for direct and VXLAN-encapsulated traffic. It checks packet counts, GRO forwarding toggles, NAT-assisted lookup behavior, performance runs, and checksum correctness after GSO/GRO interactions.

## Important APIs/Data Structures
The script defines source/destination namespaces from a random base, bare-metal and overlay IPv4/IPv6 prefixes, and `BPF_FILE=lib/xdp_dummy.bpf.o`. Helpers include `create_ns`, `create_vxlan_endpoint`, `create_vxlan_pair`, `is_ipv6`, `run_test`, `run_test_csum`, and `run_bench`. It uses `iptables`/`ip6tables` counters, `ethtool` features (`generic-receive-offload`, `rx-gro-list`, `rx-udp-gro-forwarding`, TSO/checksum controls), VXLAN, `nstat`, and `iperf3`.

## Control Flow
For IPv4 and IPv6, the script repeatedly creates a topology, applies feature flags, runs UDP GSO traffic, and compares observed packet counts against expected direct and VXLAN counts. It covers no GRO, GRO fraglist, GRO forwarding with NAT, forwarding performance with/without GRO, VXLAN overlay cases, and a final checksum path that segments aggregated traffic through a bridge and second veth pair before running `iperf3`.

## Dependencies
Requires root privileges, namespaces, veth, VXLAN, bridge, NAT tables, `jq`, `iperf3`, `nstat`, `ethtool`, `udpgso_bench_tx`, `udpgso_bench_rx`, and `lib/xdp_dummy.bpf.o`.

## Integration Points
This script integrates UDP benchmark binaries with kernel forwarding feature flags and packet counter inspection. It is a broad selftests/net coverage point for GRO forwarding behavior.

## Risks
Packet counters can include a small amount of overlay noise, so VXLAN count checks include tolerance. The test is feature- and tool-heavy; missing `iperf3`, BPF objects, VXLAN, or ethtool knobs cause failures. Performance tests require at least two CPUs and otherwise skip their performance comparison.

## Test/Build Signals
Each case prints a 40-character label and `ok`, `fail`, or `skip`. Final exit code is `ret`. Missing runtime tools or failed receivers/transmitters are reported with client/server exit codes.
