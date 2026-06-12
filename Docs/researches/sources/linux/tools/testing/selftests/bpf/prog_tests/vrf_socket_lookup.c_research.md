# Research: sources/linux/tools/testing/selftests/bpf/prog_tests/vrf_socket_lookup.c

## Purpose
Verifies that TC and XDP socket lookup helpers are VRF-aware by comparing lookup success for sockets inside and outside a VRF.

## Important APIs/Data Structures
Uses `vrf_socket_lookup` skeleton, `make_socket`, `make_server`, `attach_progs`, `bpf_tc_hook`, `bpf_tc_opts`, `bpf_xdp_attach`, `SO_BINDTODEVICE`, and BSS flags `test_xdp`, `tcp_skc`, and `lookup_status`.

## Control Flow
`setup()` creates two network namespaces, two veth pairs, and a VRF containing one interface, then attaches TC and XDP programs to both NS0 veth devices. Subtests create servers in and outside the VRF, switch to NS1, send traffic to each address/port combination, and assert expected lookup status.

## Dependencies
Depends on network namespace and VRF support, `ip`, CAP_NET_ADMIN, `network_helpers.h`, `test_progs.h`, and `vrf_socket_lookup.skel.h`.

## Integration Points
Integrates BPF socket lookup helpers with TC ingress, XDP, VRF routing/device binding, TCP/UDP socket setup, and selftest namespace cleanup.

## Risks
The current listed source passes `SOCK_STREAM` and `tcp_skc=false` for all named subtests, so the subtest names imply broader TCP/UDP/SKC coverage than the arguments express. Network setup or cleanup failures can also mask helper behavior.

## Test/Build Signals
Success requires namespace setup, TC and XDP attachment, server creation, traffic delivery, and `lookup_status` matching the four in/out VRF expectations.
