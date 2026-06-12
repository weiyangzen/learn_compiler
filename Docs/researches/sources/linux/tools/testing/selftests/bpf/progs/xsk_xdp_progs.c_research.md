# Research: sources/linux/tools/testing/selftests/bpf/progs/xsk_xdp_progs.c

## Purpose
This file provides XDP programs for AF_XDP selftests. It redirects packets to XSK sockets, drops alternating packets, populates custom metadata, selects sockets for shared UMEM, and tests tail adjustment.

## Important APIs/Data Structures
It defines an `xsk` `BPF_MAP_TYPE_XSKMAP`, static `idx`, and globals `adjust_value` and `count`. It uses `struct xdp_info` and constants from `xsk_xdp_common.h`, plus helpers `bpf_redirect_map`, `bpf_xdp_adjust_meta`, `bpf_xdp_get_buff_len`, `bpf_xdp_adjust_tail`, and `bpf_xdp_store_bytes`.

## Control Flow
`xsk_def_prog` redirects all packets to socket 0. `xsk_xdp_drop` drops every other packet. `xsk_xdp_populate_metadata` reserves metadata space, writes an incrementing count, and redirects. `xsk_xdp_shared_umem` chooses the XSK index from the last destination-MAC byte. `xsk_xdp_adjust_tail` validates initial buffer length, adjusts tail by `adjust_value`, handles `-EOPNOTSUPP`, verifies the new length, optionally writes a sequence number at the packet end, and redirects.

## Dependencies
It depends on AF_XDP XSK maps, XDP frags support for several programs, Ethernet header access, errno constants, and common AF_XDP test definitions.

## Integration Points
AF_XDP userspace tests populate `xsk`, configure `adjust_value`, and inspect received frames, metadata counters, drops, and packet tail contents.

## Risks
Tail adjustment support varies for multi-buffer/frags paths, and the code signals unsupported cases by mutating `adjust_value`. Shared-UMEM selection assumes the destination MAC encodes a valid socket index.

## Test/Build Signals
Expected signals are successful BPF load, redirects into the configured XSK map, alternating drops in the drop program, metadata `count` increments, and adjusted packet lengths matching `adjust_value` where supported.
