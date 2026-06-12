# Research: sources/linux/tools/testing/selftests/net/bareudp.sh

## Purpose
This script tests bareudp tunnel devices carrying IPv4, IPv6, and MPLS over UDPv4 and UDPv6. It builds a four-namespace chain with edge overlay addresses and intermediate bareudp encapsulation/decapsulation.

## Important APIs/Data Structures
The script uses namespace variables `NS0` through `NS3`, helper functions from `lib.sh`, veths, bareudp links, `tc flower` filters with `tunnel_key` and `mirred`, IPv4/IPv6 routes, MPLS routes, and ping/ping6.

## Control Flow
It checks bareudp iproute2 support, creates namespaces, sets up veth underlay links, configures IPv4, IPv6, and MPLS overlay routes, then runs `test_overlay()` for `ipv4`, `ipv6`, `ipv4 multiproto`, and `mpls_uc`. Each overlay creates bareudp devices in NS1/NS2, installs IPv4-underlay tc encapsulation rules, runs reachability tests, swaps to IPv6-underlay rules, reruns tests, and deletes devices/rules.

## Dependencies
It requires root, network namespaces, veth, bareudp kernel/iproute2 support, tc flower/tunnel actions, MPLS support for MPLS tests, and ping tools.

## Integration Points
The top-level net Makefile runs it as a shell selftest. It integrates route, tc, and bareudp netdevice behavior.

## Risks
The test is broad and can fail from missing optional MPLS or tc features rather than bareudp regressions. Cleanup relies on `cleanup_all_ns` from the sourced library.

## Test/Build Signals
Each reachability check prints an OK/FAIL line. `ERR=0` at exit means all overlay/underlay combinations passed; setup failures default to kselftest skip code 4.
