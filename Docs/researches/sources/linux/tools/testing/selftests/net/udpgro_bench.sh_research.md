# Research: sources/linux/tools/testing/selftests/net/udpgro_bench.sh

## Purpose
`udpgro_bench.sh` runs UDP/TCP throughput-oriented GRO/GSO benchmark combinations over a veth pair with a dummy XDP program attached on the receiving peer. It is primarily a performance and stress harness around `udpgso_bench_tx` and `udpgso_bench_rx`.

## Important APIs/Data Structures
The script defines `PEER_NS`, `BPF_FILE=lib/xdp_dummy.bpf.o`, and helpers `cleanup`, `run_one`, `run_in_netns`, `run_udp`, `run_tcp`, and `run_all`. It uses `wait_local_port_listen` from `lib.sh`, XDP attachment through `ip link set ... xdp object`, and the UDP benchmark binaries.

## Control Flow
The default path runs IPv4 and IPv6 groups. For each, `run_tcp` starts TCP receive/transmit benchmark traffic; `run_udp` runs UDP GSO and UDP GSO+GRO variants. `run_one` creates a peer namespace, configures veth IPv4/IPv6 addresses, attaches the dummy XDP object to the peer veth, starts UDP and TCP receivers, waits for UDP port 8000, and then runs the transmitter with the supplied arguments.

## Dependencies
Requires root privileges, network namespaces, veth, `iproute2`, `lib.sh`, `in_netns.sh`, built `udpgso_bench_tx`/`rx`, and `lib/xdp_dummy.bpf.o` produced by the selftest build.

## Integration Points
This script is part of the selftests/net benchmark family and reuses the common UDP GSO/GRO benchmark executables. The XDP object ties it to the BPF build outputs in the net selftests tree.

## Risks
The script fails immediately if the BPF object is missing. Background receivers are signaled on cleanup but benchmark timing is still sensitive to readiness checks. It assumes port 8000 availability in the namespace. One IPv6 TCP invocation uses the IPv4 argument variable in the source, which is a possible test coverage bug or intentional narrow path.

## Test/Build Signals
Runs print benchmark labels and throughput from the C programs. Missing `lib/xdp_dummy.bpf.o` prints `Missing ... Run 'make' first` and exits nonzero.
