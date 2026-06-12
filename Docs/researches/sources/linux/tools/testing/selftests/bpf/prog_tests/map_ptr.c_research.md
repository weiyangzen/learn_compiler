# Research: sources/linux/tools/testing/selftests/bpf/prog_tests/map_ptr.c

## Purpose
Tests BPF program access to map pointer metadata through a lightweight skeleton. It configures a ring buffer size and verifies the BPF program returns a nonzero result.

## Important APIs/data structures
Uses `map_ptr_kern.lskel.h`, lightweight skeleton fields, ring buffer map `m_ringbuf`, BSS `page_size`, and `bpf_prog_test_run_opts` with packet input/output buffers.

## Control flow
The test opens the lightweight skeleton, sets the ring buffer max entries to the host page size, loads the skeleton, stores page size in BSS, test-runs the cgroup skb program against `pkt_v4`, and expects a nonzero retval.

## Dependencies
Requires lightweight skeleton generation, ring buffer map support, cgroup skb test-run support, and packet fixtures.

## Integration points
Exercises map metadata pointer behavior from BPF code through a generated lskel rather than regular libbpf skeleton.

## Risks
The success condition is only nonzero retval; detailed semantics are in the companion BPF object. Page-size mismatch would affect the expected map metadata values.

## Test/build signals
A pass requires skeleton load, successful test run, and `topts.retval != 0`.
