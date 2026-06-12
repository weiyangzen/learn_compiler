# Research: sources/linux/tools/testing/selftests/bpf/prog_tests/xdp_bpf2bpf.c

## Purpose
Tests tracing of an XDP program with fentry/fexit BPF-to-BPF attachment and validates packet output through a perf buffer for multiple packet sizes.

## Important APIs/Data Structures
Uses `test_xdp` and `test_xdp_bpf2bpf` skeletons, `struct meta`, `struct test_ctx_s`, perf buffer callback `on_sample`, `bpf_program__set_attach_target`, `BPF_TRACE_FENTRY`, `BPF_TRACE_FEXIT`, and `bpf_prog_test_run_opts`.

## Control Flow
The test loads the target XDP skeleton, seeds its tunnel map, opens the tracing skeleton, sets fentry/fexit attach targets to `_xdp_tx_iptunnel`, loads/attaches tracing programs, creates a perf buffer, then runs packet sizes from base IPv4 to 8200 bytes and validates metadata, packet contents, and BSS trace results.

## Dependencies
Depends on `test_progs.h`, `network_helpers.h`, `test_xdp.skel.h`, `test_xdp_bpf2bpf.skel.h`, loopback ifindex lookup, and perf buffer support.

## Integration Points
Integrates XDP program-test-run, BPF-to-BPF tracing attach APIs, perf event output, and map-based target program configuration.

## Risks
Packet-size checks assume a 9000-byte maximum buffer and exact perf sample layout. Fentry/fexit attachment is sensitive to symbol name and target program BTF.

## Test/Build Signals
Passing signals include target and trace skeleton loads, successful fentry/fexit attach, `XDP_PASS` test-run results, perf samples matching metadata/content, and BSS results showing loopback ifindex and `XDP_PASS`.
