# Research: sources/linux/tools/testing/selftests/bpf/prog_tests/lwt_redirect.c

## Purpose
Tests LWT xmit BPF programs that redirect packets to tun/tap devices under normal and abnormal link states. It is explicitly a regression suite for cases that may crash the kernel.

## Important APIs/data structures
Uses `test_lwt_redirect.bpf.o` sections `redir_ingress`, `redir_egress`, `redir_ingress_nomac`, and `redir_egress_nomac`. Helpers include `open_tuntap`, AF_PACKET sockets, `PACKET_IGNORE_OUTGOING`, `wait_for_packet()`, and ICMP filters from `lwt_helpers.h`.

## Control flow
A dedicated thread runs namespace-isolated subtests through `RUN_TEST`. Setup creates a dummy `link_err`, loopback address, target tun/tap device, and two LWT BPF routes. Normal tests send ping traffic to egress and ingress target addresses and capture packets on the tun/tap fd or packet socket. Abnormal tests bring the target device down or put a VLAN over a down lower device, then only require that pings do not crash the kernel.

## Dependencies
Requires namespace and tuntap privileges, `ip`, ping, LWT BPF route support, AF_PACKET sockets, and the compiled BPF object.

## Integration points
Integrates BPF LWT redirect helpers with device state transitions, tun/tap device behavior, packet sockets, and route-based BPF attachment.

## Risks
The file warns it may crash buggy kernels. Timing uses a 250 ms receive timeout and accepts no reply from ping. Device names are fixed inside the isolated netns.

## Test/build signals
Passing signals for normal cases are observed ICMP packets on expected ingress/egress capture paths. Passing signals for down/carrier-down cases are absence of assertion failures or kernel crash.
