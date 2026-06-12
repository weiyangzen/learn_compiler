# Research: sources/linux/tools/testing/selftests/bpf/progs/xdp_features.c

## Purpose
This file implements XDP feature tests for pass, drop, aborted, tx, redirect, cpumap, devmap, and related tracepoint accounting. It recognizes echo packets and updates counters for tester and device-under-test roles.

## Important APIs/Data Structures
Maps include `stats`, `dut_stats`, `cpu_map`, and `dev_map`. Globals `tester_addr` and `dut_addr` configure expected addresses. `struct xdp_cpumap_stats` models tracepoint payload data. The code parses Ethernet, IPv4, IPv6, UDP, and a TLV header from `xdp_features.h`.

## Control Flow
`xdp_process_echo_packet` validates protocol, addresses, UDP port, and TLV type. `xdp_update_stats` increments the selected array map. Tester programs count tx/rx and pass. DUT programs exercise XDP actions: pass, drop, aborted, tx with MAC swap, redirect to cpumap, and cpumap-to-devmap redirect. Tracepoint programs count XDP exceptions and cpumap kthread events.

## Dependencies
It depends on network headers, endian helpers, `bpf_redirect_map`, map lookup helpers, BTF tracepoint attachment, and constants from `xdp_features.h`.

## Integration Points
Userspace selftests load selected entry points while sending crafted echo traffic. Map counters provide the observable test signal for action and tracepoint paths.

## Risks
Packet parsing assumes simple IPv4/IPv6 UDP without extension headers or VLANs. The code intentionally ignores helper return values in some counting paths, so tests must infer behavior through counters and XDP action effects.

## Test/Build Signals
Expected signals are successful BPF load for XDP, XDP cpumap, and `tp_btf` programs, plus counter increments in `stats` or `dut_stats` matching the selected action.
