# Research: sources/linux/tools/testing/selftests/bpf/prog_tests/lwt_seg6local.c

## Purpose
End-to-end test for Segment Routing IPv6 local actions implemented with BPF. It validates an SRH manipulation chain that carries a UDP datagram from namespace 1 to namespace 6.

## Important APIs/data structures
Uses `test_lwt_seg6local.bpf.o` sections `encap_srh`, `add_egr_x`, `pop_egr`, and `inspect_t`. The topology has six namespaces, ten veth endpoints, fb00/fd00/fc42 IPv6 addresses, and seg6local End.BPF routes.

## Control flow
`setup()` creates namespaces, veth links, IPv6 addresses, forwarding sysctls, route table 117, an LWT BPF encap route, and three End.BPF seg6local routes. `test_lwt_seg6local()` starts a UDP server in namespace 6 bound to `fb00::6`, starts a client socket in namespace 1 bound to `fb00::1`, sends `foobar`, reads it from the server, compares content, and cleans all namespaces.

## Dependencies
Requires IPv6, segment routing support, namespace privileges, `ip` support for `seg6local action End.BPF`, and the BPF object.

## Integration points
Integrates LWT BPF, SRv6 local actions, IPv6 routing, route tables, and network namespace helpers.

## Risks
Large topology setup is command-heavy and root dependent. Missing seg6 sysctls, disabled IPv6 forwarding, or unsupported iproute2 features will fail setup.

## Test/build signals
A pass requires topology setup success, UDP send byte count equal to payload size, read byte count equal to buffer size, and payload string equality with `foobar`.
