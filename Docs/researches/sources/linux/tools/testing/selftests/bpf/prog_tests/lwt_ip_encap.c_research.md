# Research: sources/linux/tools/testing/selftests/bpf/prog_tests/lwt_ip_encap.c

## Purpose
Tests LWT BPF IP/GRE encapsulation for IPv4 and IPv6, with and without VRF, in both egress and ingress attachment modes. It verifies that BPF LWT encap can route around removed direct routes and that failure cases stop forwarding.

## Important APIs/data structures
Uses `test_lwt_ip_encap.bpf.o` sections `encap_gre` and `encap_gre6`, extensive `ip` command setup, `open_netns`, `start_server_str`, `connect_to_addr_str`, and ping helpers. The topology uses three namespaces and eight veth devices with top and bottom routes plus GRE/IP6GRE devices.

## Control flow
Each public test function starts egress and ingress subtests for one IP family/VRF mode. `lwt_ip_encap()` creates namespaces, builds the veth/route/GRE topology, verifies baseline pings, deletes NS2-to-destination routes to force failure, installs LWT BPF routes, verifies pings recover, optionally runs a GSO TCP test, then removes or replaces GRE routes with unreachable routes and expects pings to fail. Namespace cleanup runs unconditionally at exit.

## Dependencies
Requires root/network namespace privileges, `ip` with LWT BPF route support, GRE/IP6GRE tunnel support, ping/ping6, and the compiled BPF object.

## Integration points
Integrates BPF LWT route encap with Linux routing, VRF, GRE, IPv6 forwarding, and TCP GSO behavior.

## Risks
This is environment-sensitive: route setup, DAD/rp_filter sysctls, VRF support, tunnel modules, and ping binaries can affect results. GSO testing is skipped under VRF because source/device routing is harder to make deterministic.

## Test/build signals
Passing signals include baseline ping success, ping failure after route deletion, ping success after LWT encap routes, optional GSO send/receive success, and ping failure after GRE reachability is removed.
