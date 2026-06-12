# Research: sources/linux/tools/testing/selftests/bpf/prog_tests/xdp_pull_data.c

## Purpose
Tests `bpf_xdp_pull_data` helper behavior for linear and multi-buffer packets, including headroom/tailroom edge cases and invalid pull lengths.

## Important APIs/Data Structures
Uses `test_xdp_pull_data` skeleton, `struct xdp_md`, BSS fields `data_len`, `pull_len`, `xdpf_sz`, and `sinfo_sz`, sentinel constants `PULL_MAX`, `PULL_PLUS_ONE`, and `XDP_PACKET_HEADROOM`.

## Control Flow
`find_xdp_sizes()` runs a helper BPF program to infer `xdp_frame` and `skb_shared_info` space. `run_test()` creates a buffer, plants marker bytes around offset 1024, sets synthetic context data/meta bounds and BSS pull length, runs the pull program, then checks return value, final linear size, total output size, and marker preservation. `test_xdp_pull_data_basic()` runs valid and invalid scenarios.

## Dependencies
Depends on `test_progs.h`, `network_helpers.h`, page size, and `test_xdp_pull_data.skel.h`.

## Integration Points
Integrates XDP multi-buffer test-run context with helper boundary handling and BPF-side inferred frame layout.

## Risks
The maximum pull calculations depend on kernel layout and cache alignment. Marker checks assume BPF directly reads offset 1024 and that buffer sizes are sufficient.

## Test/Build Signals
Success includes successful inferred sizes, expected `XDP_PASS` or `XDP_DROP` for each case, correct `ctx.data_end` after valid pulls, unchanged total output size, and preserved marker bytes.
