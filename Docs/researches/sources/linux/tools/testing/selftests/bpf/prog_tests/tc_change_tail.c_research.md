# Research: sources/linux/tools/testing/selftests/bpf/prog_tests/tc_change_tail.c

## Purpose
This selftest checks a TCX-attached BPF program that calls packet tail adjustment logic. It verifies both successful and rejected `bpf_skb_change_tail()` behavior by sending short datagrams over loopback and reading the program's return status from BSS.

## Important APIs/data structures
- `LIBBPF_OPTS(bpf_tcx_opts, tcx_opts)` configures the TCX link attachment.
- `bpf_program__attach_tcx()` attaches `skel->progs.change_tail` to loopback ifindex `1`.
- `create_pair()`, `xsend()`, and `recv()` drive packet delivery through connected UDP sockets.
- `skel->data->change_tail_ret` reports the BPF helper return code.

## Control flow
`test_tc_change_tail()` opens and loads `test_tc_change_tail`, attaches the `change_tail` program to TCX, creates an IPv4 datagram socket pair, and sends four payload variants: `"Tr"`, `"G"`, `"E"`, and `"Z"`. The first two cases expect successful packet handling and a zero helper return. The latter two expect `-EINVAL`, while still confirming that the one-byte packet is received.

## Dependencies
The test depends on `test_progs.h`, `linux/pkt_cls.h`, `socket_helpers.h`, and the generated `test_tc_change_tail.skel.h`. It assumes TCX is available for the loopback device.

## Integration points
The test uses the modern BPF link based TCX API and stores the returned link in `skel->links.change_tail` so skeleton destruction can clean it up. It integrates socket-level traffic generation with BPF program BSS assertions.

## Risks
Socket creation or packet delivery failures can mask helper-specific behavior. The test depends on exact program-side classification of payload bytes; changes in the BPF program's payload parser require matching userspace expectations. Cleanup closes sockets only after the explicit send/receive sequence, so early failure relies on skeleton teardown for link cleanup.

## Test/build signals
Passing signals are successful skeleton load, TCX link attach, socket pair creation, expected send/receive byte counts, and `change_tail_ret` values of `0` or `-EINVAL` for the corresponding cases.
