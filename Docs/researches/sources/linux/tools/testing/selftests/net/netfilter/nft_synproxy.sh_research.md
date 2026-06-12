# Research: sources/linux/tools/testing/selftests/net/netfilter/nft_synproxy.sh

## Purpose
This selftest validates nftables TCP SYN proxying in a routed namespace topology. It ensures a connection can succeed when initial SYN packets are not tracked and normal forwarded SYNs would otherwise be dropped.

## Important APIs/Data Structures
The topology has router namespace `nsr` between client `ns1` and server `ns2`. The nft `inet filter` table defines a `prerouting` chain that marks inbound SYNs from `veth0` as `notrack`, and a `forward` chain that accepts established traffic, applies `synproxy`, drops invalid traffic, and drops remaining SYNs.

## Control Flow
The script checks `nft` and `iperf3`, creates namespaces and veth pairs, enables IPv4 forwarding and strict conntrack TCP mode (`nf_conntrack_tcp_loose=0`), confirms ping reachability, starts an `iperf3` server, installs the synproxy ruleset, and runs a bounded `iperf3` client transfer from `ns1` to `ns2`.

## Dependencies
It sources `lib.sh` and requires `nft`, `iperf3`, `ip`, `ping`, `modprobe`, conntrack support, nft `synproxy`, and namespace/veth support.

## Integration Points
The test integrates conntrack, nft raw-priority notrack handling, forwarded packet filtering, and the userspace `iperf3` workload. It uses kselftest skip code through `lib.sh`.

## Risks
The test relies on `iperf3` startup timing and exact synproxy feature availability. Kernels without the relevant nft expression or conntrack module support will skip or fail rule installation.

## Test/Build Signals
Success prints `PASS: synproxy connection successful`. If `iperf3` fails, the script dumps the router nft ruleset and exits nonzero. No compilation is required.
