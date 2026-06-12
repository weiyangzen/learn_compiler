# Research: sources/linux/tools/testing/selftests/bpf/prog_tests/parse_tcp_hdr_opt.c

## Purpose
Tests TCP header option parsing in XDP programs, both with direct packet access and dynptr-based parsing.

## Important APIs/data structures
Uses `test_parse_tcp_hdr_opt.skel.h`, `test_parse_tcp_hdr_opt_dynptr.skel.h`, `test_tcp_hdr_options.h`, a packed IPv6/TCP test packet with 16 option bytes, and BSS `server_id`.

## Control flow
Each subtest loads its skeleton, writes the BPF-defined option kind into the synthetic packet, runs `xdp_ingress_v6` three times through `bpf_prog_test_run_opts`, expects `XDP_PASS`, and verifies `server_id == 0xBBBBBBBB`.

## Dependencies
Requires XDP test-run support, generated skeletons, packet structures from `network_helpers.h`, and shared TCP option constants.

## Integration points
Provides host-side packet input for BPF TCP option parser implementations.

## Risks
The global `pkt` object is mutated between subtests but the mutation is the same semantic option-kind assignment. Packet layout and `tcp.doff` must stay consistent with the options length.

## Test/build signals
Passing signals are successful XDP test runs, `XDP_PASS` retval, and extracted server ID `0xBBBBBBBB` for both parser variants.
