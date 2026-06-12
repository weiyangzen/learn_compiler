# Research: sources/linux/tools/testing/selftests/net/lib/xdp_native.bpf.c

## Purpose
This BPF object provides a configurable XDP program for native XDP tests. It can pass, drop, transmit, grow/shrink tail data, grow/shrink head data, update lengths/checksums, and record per-action statistics for UDP packets matching a configured port.

## Important APIs/Data Structures
- `map_xdp_setup` stores mode, port, adjustment offset, and adjustment tag.
- `map_xdp_stats` stores counters for RX, pass, drop, TX, and abort events.
- Modes include `XDP_MODE_PASS`, `XDP_MODE_DROP`, `XDP_MODE_TX`, `XDP_MODE_TAIL_ADJST`, and `XDP_MODE_HEAD_ADJST`.
- Helpers parse UDP over IPv4/IPv6, swap MAC/IP addresses for TX, update IP/UDP lengths, and fold checksums.
- Entry points are `xdp_prog` for linear XDP and `xdp_prog_frags` for fragmented XDP.

## Control Flow
`xdp_prog_common` reads mode and port from `map_xdp_setup`, then dispatches to the selected handler. Each handler filters on destination UDP port. Pass/drop/TX handlers return the corresponding XDP action; adjustment handlers mutate packet head/tail and headers, returning pass on success or aborted on mutation failure.

## Dependencies
It depends on XDP BPF helpers and kfuncs such as `bpf_xdp_pull_data`, `bpf_xdp_get_buff_len`, `bpf_xdp_adjust_tail`, `bpf_xdp_adjust_head`, `bpf_xdp_load_bytes`, `bpf_xdp_store_bytes`, and checksum helpers.

## Integration Points
Built by `net/lib/Makefile`; user-space tests configure maps using helpers like `bpf_map_set` and read stats from `map_xdp_stats`. It is designed to exercise native and frags XDP behavior.

## Risks
Packet mutation is verifier-sensitive and offset-limited. IPv6 extension headers are not parsed. Checksum and length updates must remain synchronized with head/tail changes, or packets may be aborted or corrupted. Some helpers may be unavailable on older kernels.

## Test/Build Signals
Build success produces `xdp_native.bpf.o`. Runtime signals are map statistics and expected packet behavior: pass/drop/TX counts, successful packet length/tag changes, or abort counts for invalid adjustments.
