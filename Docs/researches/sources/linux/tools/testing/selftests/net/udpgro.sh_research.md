# Research: sources/linux/tools/testing/selftests/net/udpgro.sh

## Purpose
`udpgro.sh` runs functional UDP GRO tests using `udpgso_bench_tx` and `udpgso_bench_rx` across a veth-connected peer namespace. It verifies plain receive, GRO aggregation, UDP_GRO cmsg reporting, NAT lookup corner cases, and multiple GRO-enabled sockets.

## Important APIs/Data Structures
Key helpers are `cfg_veth`, `run_one`, `run_test`, `run_one_nat`, `run_nat_test`, `run_one_2sock`, `run_2sock_test`, and `run_all`. It uses `lib.sh` for `wait_local_port_listen`, a generated peer namespace name, `iptables`/`ip6tables` NAT rules, `ethtool -K gro on`, and the UDP benchmark binaries.

## Control Flow
`run_all` builds IPv4 and IPv6 argument sets. Each test executes inside `in_netns.sh`; subprocess helpers create the veth topology, start one or more receivers in the peer namespace, wait for UDP port readiness, run the transmitter, then wait and aggregate exit status. NAT tests DNAT packets so GRO lookup and delivery socket differ. Two-socket tests validate that the correct GRO socket receives aggregated packets.

## Dependencies
Requires root privileges, network namespaces, veth, `ethtool`, `iptables`/`ip6tables`, `udpgso_bench_tx`, `udpgso_bench_rx`, `in_netns.sh`, and `lib.sh`.

## Integration Points
This is a shell-level functional wrapper around the UDP benchmark C programs. It contributes to selftests/net coverage for kernel UDP GRO receive behavior.

## Risks
Port readiness, background receiver cleanup, and NAT rule behavior are timing-sensitive. `tx_args`/`rx_args` are split by the literal string `rx`, so argument composition must avoid accidental separator matches. IPv6 behavior depends on `udpgso_bench_rx` defaulting to IPv6 when `-4` is omitted.

## Test/Build Signals
Each case prints a label and `ok` or `failed`; final exit status is the accumulated `ret`. Missing benchmark binaries or namespace permissions cause early failures.
