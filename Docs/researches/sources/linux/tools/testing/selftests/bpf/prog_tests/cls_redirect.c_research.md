# Research: sources/linux/tools/testing/selftests/bpf/prog_tests/cls_redirect.c

## Purpose
Tests TC classifier redirect/decapsulation behavior for GUE-encapsulated IPv4 and IPv6 TCP/UDP packets across inlined, subprogram, and dynptr implementations.

## Important APIs/data structures
Uses `test_cls_redirect`, `test_cls_redirect_subprogs`, and `test_cls_redirect_dynptr` skeletons plus `encap_headers_t` from `progs/test_cls_redirect.h`. `struct test_cfg` drives protocol, known/unknown connection, hop count, TCP flags, and expected accept/forward result.

## Control flow
Each skeleton variant sets rodata encapsulation constants, loads, and calls `test_cls_redirect_common`. The common path builds real loopback TCP/UDP sockets for address/port tuples, synthesizes encapsulated packets with `build_input`, runs the BPF program through `bpf_prog_test_run_opts`, expects `TC_ACT_REDIRECT`, and infers decapsulation from output size.

## Dependencies
Requires loopback networking, packet header definitions, test-run support for classifier programs, and generated skeletons.

## Integration points
Compares three BPF implementation styles against the same userspace packet generator.

## Risks
Synthetic packet construction must stay aligned with the BPF-side parser layout.

## Test/build signals
Success is `TC_ACT_REDIRECT` for all cases, with decapsulation only for `ACCEPT` cases.
