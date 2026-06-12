# Research: sources/linux/tools/testing/selftests/net/vrf_route_leaking.sh

## Purpose
`vrf_route_leaking.sh` tests ICMP error routing and local connectivity when routes are leaked between VRFs. It covers symmetric and asymmetric routing topologies for IPv4 and IPv6, including TTL exceeded, traceroute, fragmentation/packet-too-big, local ping, TCP, and UDP cases.

## Important APIs/Data Structures
Address constants define host/router addresses for two networks. Helpers include `setup_vrf`, `create_vrf`, `setup_sym`, `setup_asym`, connectivity checks, traceroute availability checks, IPv4/IPv6 test functions, `run_cmd`, and `run_cmd_grep`. Test lists are stored in `TESTS_IPV4` and `TESTS_IPV6`.

## Control Flow
CLI options select IPv4, IPv6, or a named test. Each test builds either the symmetric topology with one router (`r1`) leaking between VRFs `blue` and `red`, or the asymmetric topology with return traffic via `r2`. After basic connectivity, tests run ping/traceroute/nettest commands and grep for expected ICMP source/error text or validate local VRF socket connectivity. The main loop maps requested test names to functions, then cleans namespaces and prints pass/fail totals.

## Dependencies
Requires root privileges, `lib.sh`, namespaces, veth, bridge, VRF, `iproute2`, `ping`/`ping6`, optional `traceroute`/`traceroute6`, and generated `nettest`.

## Integration Points
This is a selftests/net shell script using shared namespace/logging helpers and the generated `nettest` program for TCP/UDP local VRF checks.

## Risks
String matching against `ping` and `traceroute` output is userspace-version sensitive. Asymmetric topology intentionally lacks a red-to-blue route, so only specific ICMP paths are meaningful. MTU tests depend on configured 1400-byte MTU on the red-side interface.

## Test/Build Signals
Each test section prints a banner and `TEST: ... [ OK ]` or `[FAIL]`. Missing traceroute tools cause skip messages for those specific tests. Final exit status is `ret`.
