# Research: sources/linux/tools/testing/selftests/bpf/prog_tests/test_dst_clear.c

## Purpose
This test verifies that a TCX-attached BPF program can observe and clear skb destination cache state for loopback UDP traffic in a network namespace test.

## Important APIs/data structures
The test uses `test_dst_clear` skeleton state, `LIBBPF_OPTS(bpf_tcx_opts, tcx_opts)`, `bpf_program__attach_tcx()`, `make_sockaddr()`, and a UDP socket. BSS booleans `had_dst` and `dst_cleared` are the observable result fields.

## Control flow
`test_ns_dst_clear()` opens and loads the skeleton, assigns `1.0.0.1/8` to loopback, attaches `dst_clear` to the loopback TCX hook, sends a UDP datagram to the configured address and port, then asserts that the BPF program saw a destination and cleared it. A single `fail` label destroys the skeleton.

## Dependencies
The file depends on `test_progs.h`, `network_helpers.h`, netdevice name resolution through `if_nametoindex("lo")`, shell `ip` command execution through `SYS`, and `test_dst_clear.skel.h`.

## Integration points
The entry point is `test_ns_dst_clear()`, using the selftest namespace variant naming convention. It touches the loopback device and TCX attach path.

## Risks
The loopback address is not removed explicitly; test isolation relies on the surrounding namespace harness. TCX support and permission to mutate loopback addressing are required.

## Test/build signals
Pass signals are successful skeleton load, TCX attach, datagram send length equal to buffer size, and true `had_dst`/`dst_cleared` BSS fields.
