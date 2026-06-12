# Research: sources/linux/tools/testing/selftests/bpf/prog_tests/xdp_adjust_tail.c

## Purpose
Validates `bpf_xdp_adjust_tail` shrink/grow behavior for linear and fragmented XDP test-run packets, including page-size-specific cases and content preservation.

## Important APIs/Data Structures
Uses `test_xdp_adjust_tail_shrink.bpf.o`, `test_xdp_adjust_tail_grow.bpf.o`, `bpf_prog_test_load`, raw object loading, `bpf_prog_test_run_opts`, packet fixtures, dynamic buffers, and `struct xdp_md`-indirect test signals via packet size/first byte.

## Control Flow
`test_xdp_adjust_tail()` dispatches shrink, grow, grow2, fragment-shrink, and fragment-grow subtests. Each subtest loads the BPF object, runs fixed-size packet buffers, checks return codes and output sizes, and for grow cases verifies old bytes, inserted zeroed bytes, and untouched tail bytes.

## Dependencies
Depends on `test_progs.h`, `network_helpers.h`, page-size behavior, architecture-specific tailroom constants, and the two XDP adjust-tail object files.

## Integration Points
Integrates helper behavior with BPF test-run copy-out semantics, multi-buffer XDP emulation, and architecture-specific skb tailroom constraints.

## Risks
Expected sizes vary by page size and architecture. Content checks are sensitive to kernel initialization and copy-out behavior, especially `ENOSPC` for limited output buffers.

## Test/Build Signals
Success includes expected `XDP_DROP`/`XDP_TX` returns, exact adjusted output sizes, expected `errno == ENOSPC` in the limited-copy case, and correct byte preservation/zeroing around tail growth.
