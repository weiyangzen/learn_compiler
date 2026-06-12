# Research: sources/linux/tools/testing/selftests/net/udpgro_frglist.sh

## Purpose
`udpgro_frglist.sh` tests UDP GRO fraglist behavior while BPF programs touch packet data. It runs UDP GSO/GRO and TCP paths across a veth pair with `rx-gro-list` enabled and a NAT6-to-4 BPF transformation in the receive namespace.

## Important APIs/Data Structures
Important state includes `PEER_NS`, `BPF_FILE=lib/xdp_dummy.bpf.o`, and the required `nat6to4.bpf.o`. Helpers are `cleanup`, `run_one`, `run_in_netns`, `run_udp`, `run_tcp`, and `run_all`. It uses XDP attachment plus `tc clsact` ingress and egress BPF filters.

## Control Flow
`run_all` runs only IPv6 source traffic. `run_one` creates the peer namespace/veth pair, enables `rx-gro-list`, attaches dummy XDP, attaches `nat6to4.bpf.o` tc filters for ingress IPv6 NAT and egress IPv4 SNAT, starts a receiver with supplied args, waits for UDP port readiness, and invokes the transmitter. UDP runs cover GSO with receive verification and GSO+GRO.

## Dependencies
Requires root privileges, namespace/veth support, `tc`, XDP, clsact BPF, `lib/xdp_dummy.bpf.o`, `nat6to4.bpf.o`, `udpgso_bench_tx`, `udpgso_bench_rx`, `lib.sh`, and `in_netns.sh`.

## Integration Points
This is a specialized selftests/net wrapper combining UDP GSO/GRO benchmark tools with BPF datapath transformations. It depends on build artifacts outside this script.

## Risks
The script is sensitive to BPF object section names (`schedcls/ingress6/nat_6`, `schedcls/egress4/snat4`) and tc attachment support. There are debug-style `echo` statements in `run_one`/`run_in_netns`. It exits `-1` for missing objects, which shell reports as 255.

## Test/Build Signals
Missing BPF helpers produce explicit messages to run `make`. Otherwise, benchmark success/failure propagates from the receiver/transmitter programs.
