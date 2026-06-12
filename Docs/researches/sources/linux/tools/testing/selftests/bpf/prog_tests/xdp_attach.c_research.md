# Research: sources/linux/tools/testing/selftests/bpf/prog_tests/xdp_attach.c

## Purpose
Tests XDP attach/replace/detach semantics on loopback and verifies invalid BPF-link attach flags produce a traceable error message.

## Important APIs/Data Structures
Uses `bpf_xdp_attach`, `bpf_xdp_detach`, `bpf_xdp_query_id`, `bpf_prog_get_info_by_fd`, `bpf_link_create`, `perf_buffer`, `test_xdp_attach_fail` skeleton, and `struct xdp_errmsg`.

## Control Flow
`test_xdp_attach()` loads three XDP programs, attaches one with replace semantics, validates IDs, tests failed replacement without expected old FD, tests successful replacement with `old_prog_fd`, and validates detach behavior. `test_xdp_attach_fail()` attaches a tracing skeleton, attempts `bpf_link_create` with invalid flags, polls a perf buffer, and checks the emitted error string. `serial_test_xdp_attach()` runs object variants and failure capture.

## Dependencies
Depends on `test_progs.h`, `test_xdp_attach_fail.skel.h`, `test_xdp.bpf.o`, `test_xdp_dynptr.bpf.o`, `xdp_dummy.bpf.o`, and loopback ifindex 1.

## Integration Points
Integrates legacy netlink-style XDP attach APIs, BPF link creation, perf-buffer error reporting, and selftest subtests.

## Risks
The error-message assertion is string sensitive. Loopback may already have XDP state if cleanup from prior tests failed, so serial execution and cleanup are important.

## Test/Build Signals
Passing signals include correct program IDs after attach/replace, expected failures for stale old FDs and invalid flags, successful detach, and captured `"Invalid XDP flags for BPF link attachment"`.
