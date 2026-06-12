# Research: sources/linux/tools/testing/selftests/drivers/net/xdp.py

## Purpose
Python kselftest suite for native XDP driver support, including pass/drop/tx, multi-buffer handling, head and tail adjustment, qstats accounting, and multi-buffer program replacement rules.

## Important APIs/Data Structures
`NetDrvEpEnv`, `EthtoolFamily`, `NetdevFamily`, `ip link ... xdpdrv obj`, BPF map helpers `bpf_map_set`/`bpf_map_dump`/`bpf_prog_map_ids`, `socat`, qstats netlink, ethtool rings/channels netlink, and enums `TestConfig`, `XDPAction`, `XDPStats`.

## Control Flow
Within a network driver endpoint environment, the suite loads `xdp_native.bpf.o` or `xdp_dummy.bpf.o` sections on the local interface, configures BPF maps for a mode and UDP port, exchanges packets with a remote host, and validates data plus BPF stats. Single-buffer and multi-buffer variants cover PASS, DROP, and TX. Adjustment tests iterate packet sizes and offsets, checking payload growth or shrinkage. Qstats sends 1000 packets and compares interface-level counters. The update test ensures a multi-buffer XDP program cannot be replaced by a single-buffer program under jumbo MTU when unsupported.

## Dependencies
Requires Python selftest libraries, compiled BPF objects in the net lib directory, driver native XDP support, `socat` locally and remotely, BPF filesystem/tool support, netlink families, and a paired remote endpoint.

## Integration Points
Part of drivers/net selftests and relies on shared Python infrastructure for endpoint setup, remote command execution, defer cleanup, and kselftest reporting.

## Risks
Timing around UDP listeners and stats settling can flake. Head-adjust tests branch around HDS thresholds and may skip meaningful offsets on some drivers. Map names must match the BPF object. Native XDP attachment can disrupt the tested interface until cleanup runs.

## Test/Build Signals
`ksft_run` emits variant-aware kselftest results; failures are raised as `KsftFailEx`, and unsupported capabilities raise skips.
