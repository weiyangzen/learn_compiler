# Research: sources/linux/tools/testing/selftests/bpf/prog_tests/xdp.c

## Purpose
Tests a basic XDP IP tunnel program against IPv4 and IPv6 packets with `BPF_PROG_TEST_RUN`.

## Important APIs/Data Structures
Uses `struct vip`, `struct iptnl_info`, `pkt_v4`, `pkt_v6`, `bpf_prog_test_load`, `bpf_find_map`, `bpf_map_update_elem`, `bpf_prog_test_run_opts`, `struct iphdr`, and `struct ipv6hdr`.

## Control Flow
The test loads `test_xdp.bpf.o`, populates `vip2tnl` for IPv4 and IPv6 keys, runs the XDP program on an IPv4 packet, checks `XDP_TX`, output length, and IPIP protocol, then repeats for IPv6 and checks encapsulation as IPv6.

## Dependencies
Depends on `test_progs.h`, `network_helpers.h`, packet fixtures, and `test_xdp.bpf.o`.

## Integration Points
Integrates map-driven XDP tunnel behavior with the userspace program-test-run interface.

## Risks
Output-size and protocol assertions are tightly coupled to packet fixture layout and tunnel program behavior.

## Test/Build Signals
Success is a loadable XDP object, successful map updates, `XDP_TX` for both packet families, expected output sizes of 74 and 114 bytes, and expected encapsulation protocol fields.
