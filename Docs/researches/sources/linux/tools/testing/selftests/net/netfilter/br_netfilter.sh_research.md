# Research: sources/linux/tools/testing/selftests/net/netfilter/br_netfilter.sh

## Purpose
`br_netfilter.sh` stress-tests legacy `br_netfilter` with connection tracking on bridged broadcast and multicast-like traffic. It checks that repeated broadcast pings through bridge/macvlan combinations do not taint the kernel.

## Important APIs/Data Structures
The script creates five namespaces, a bridge `br0`, veth bridge ports, a macvlan on `br0`, and a macvlan over a non-port veth that is then enslaved to the bridge. It installs nftables rules in `ns0` to enable conntrack in input and drop bridge-forwarded broadcast ICMP.

## Control Flow
After tool and taint checks, the script builds the topology, loads `br_netfilter`, enables `bridge-nf-call-iptables`, configures addresses, verifies unicast connectivity, then runs many broadcast ping attempts from several namespaces. It finally rechecks kernel taint.

## Dependencies
It depends on `lib.sh`, root, `nft`, `ip`, bridge, veth, macvlan, `br_netfilter`, IPv4 ping, and `/proc/sys/kernel/tainted`.

## Integration Points
The test targets bridge netfilter and conntrack interaction in `ns0`, with external namespaces acting as traffic sources and receivers.

## Risks
It intentionally exercises a historically fragile bridge/conntrack path; failures may appear as kernel taint rather than command failures. Packet counts are scaled down when `KSFT_MACHINE_SLOW=yes`.

## Test/Build Signals
Connectivity failures print nft rulesets and set `ret=1`. A clean final taint check prints `PASS: kernel not tainted`; nonzero taint prints `dmesg` and fails.
