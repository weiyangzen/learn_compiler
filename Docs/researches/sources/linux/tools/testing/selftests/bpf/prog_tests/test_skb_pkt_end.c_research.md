# Research: sources/linux/tools/testing/selftests/bpf/prog_tests/test_skb_pkt_end.c

## Purpose
This file sanity-tests skb packet-end handling by running the `skb_pkt_end` BPF program against a canned IPv4 packet with checksum-complete test-run flags.

## Important APIs/data structures
It uses `skb_pkt_end` skeleton, packet fixture `pkt_v4`, and `LIBBPF_OPTS(bpf_test_run_opts)` with `BPF_F_TEST_SKB_CHECKSUM_COMPLETE`. `sanity_run()` expects program retval `123`.

## Control flow
`test_test_skb_pkt_end()` opens/loads the skeleton, attaches it, then invokes `sanity_run()` on `main_prog`. Cleanup destroys the skeleton.

## Dependencies
Dependencies include `test_progs.h`, `network_helpers.h`, `skb_pkt_end.skel.h`, and libbpf test-run support for skb checksum-complete mode.

## Integration points
This is a compact verifier/runtime integration test for packet boundary access through the selftest test-run API.

## Risks
The test relies on the global `pkt_v4` fixture and hard-coded retval semantics from the BPF program. It does not exercise live network traffic.

## Test/build signals
Pass signals are skeleton load/attach success, `bpf_prog_test_run_opts()` success, and retval exactly `123`.
