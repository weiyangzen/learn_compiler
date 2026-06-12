# Research: sources/linux/tools/testing/selftests/bpf/prog_tests/xdp_adjust_frags.c

## Purpose
Tests XDP fragment update behavior across linear head data, single fragments, cross-boundary ranges, and unsupported oversized buffers.

## Important APIs/Data Structures
Uses raw libbpf object loading for `test_xdp_update_frags.bpf.o`, `bpf_prog_test_run_opts`, dynamic buffers, `/proc/sys/net/core/max_skb_frags`, and marker bytes at selected offsets.

## Control Flow
`test_xdp_update_frags()` loads the first BPF program, runs it on 128-byte and 9000-byte buffers with offsets that land in the head, a fragment, or across fragment boundaries, and asserts marker bytes change from `0xaa` to `0xbb`. It then constructs a buffer larger than supported fragment capacity and expects `-ENOMEM`.

## Dependencies
Depends on `test_progs.h`, `network_helpers.h`, the BPF object file, page size, and the kernel `max_skb_frags` sysctl.

## Integration Points
Integrates XDP test-run multi-buffer emulation with BPF-side fragment writes.

## Risks
The unsupported-size calculation assumes test-run linear area size and sysctl behavior. Page size and fragment accounting changes can shift expected errors.

## Test/Build Signals
Passing signals include successful object load, `XDP_PASS`, marker mutations at all selected offsets, and `-ENOMEM` for a buffer exceeding supported fragment count.
