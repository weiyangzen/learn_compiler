# Research: sources/linux/tools/testing/selftests/net/veth.sh

## Purpose
`veth.sh` tests veth feature interactions among GRO, UDP GRO forwarding, TSO, XDP, and channel counts. It validates feature flag propagation, aggregation behavior, invalid channel operations, and optional stress while changing queues and sending traffic.

## Important APIs/Data Structures
Important helpers include `create_ns`, `chk_gro_flag`, `chk_tso_flag`, `chk_channels`, `chk_gro`, `__change_channels`, `__send_data`, and `do_stress`. State includes random namespace names, IPv4/IPv6 veth prefixes, CPU count, optional `STRESS`, and `BPF_FILE=lib/xdp_dummy.bpf.o`.

## Control Flow
The script verifies the dummy BPF object exists, then creates several fresh veth topologies. It checks GRO behavior with XDP attach/detach while links are up/down, default and changed channel counts, aggregation with TSO off, invalid channel settings when XDP constrains queue relationships, feature propagation after down/up transitions, and final non-aggregation when GRO/TSO are disabled. Optional `-s` runs stress by changing channels while multiple transmitters send data.

## Dependencies
Requires root privileges, namespaces, veth, `ethtool`, `nstat`, `udpgso_bench_tx`, `udpgso_bench_rx`, XDP attach support, and `lib/xdp_dummy.bpf.o`.

## Integration Points
This script integrates veth kernel feature controls with the UDP benchmark programs and BPF build output. It is part of selftests/net device feature regression coverage.

## Risks
Tests depend on CPU count; some channel scenarios run only when enough CPUs are available. Feature names in `ethtool -k`/`-l` output are parsed textually. Aggregation checks rely on `nstat IpInReceives` deltas and can be affected by stray packets despite isolated namespaces.

## Test/Build Signals
Each assertion prints a fixed-width label and `ok` or `fail`. Missing BPF output prints `Missing lib/xdp_dummy.bpf.o. Run 'make' first`. Final exit status is `ret`.
