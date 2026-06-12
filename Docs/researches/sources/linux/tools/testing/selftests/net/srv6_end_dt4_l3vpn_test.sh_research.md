# Research: sources/linux/tools/testing/selftests/net/srv6_end_dt4_l3vpn_test.sh

## Purpose
`srv6_end_dt4_l3vpn_test.sh` validates SRv6 `End.DT4` behavior for IPv4 L3 VPN services. It builds two tenant VPNs over an IPv6 underlay and checks same-tenant connectivity plus cross-tenant isolation.

## Important APIs and Data Structures
Important constants are `LOCALSID_TABLE_ID=90`, underlay `IPv6_RT_NETWORK=fd00`, host network `IPv4_HS_NETWORK=10.0.0`, and `VPN_LOCATOR_SERVICE=fc00`. Core functions mirror the topology phases: `setup_rt_networking`, `setup_hs`, `setup_vpn_config`, connectivity check helpers, and test groups for routers, host-to-gateway, host VPN, and isolation.

## Control Flow
After root/tool/VRF checks, the script creates a veth underlay between routers `rt_1` and `rt_2`, creates host namespaces for tenants 100 and 200, attaches each host to a tenant VRF on its access router, enables IPv4 forwarding and proxy ARP, and installs SRv6 encap routes and `End.DT4 vrftable` decap routes. It then pings router underlay addresses, tenant gateways, same-tenant remote hosts, and verifies cross-tenant host pings fail.

## Dependencies
It depends on `lib.sh`, root privileges, `ip`, `modprobe vrf`, VRF strict mode, veth/network namespaces, IPv4 forwarding, IPv6 forwarding, proxy ARP, SRv6 encap routes, `seg6local action End.DT4`, and `ping`.

## Integration Points
The test integrates SRv6 IPv6 underlay routing with IPv4 VRF lookup on decapsulation. It reuses kselftest namespace helpers and iproute2 route syntax to exercise the kernel data path.

## Risks
All tenants reuse the same IPv4 host subnet, so VRF isolation is required for correctness and also makes misconfiguration hard failures. The script assumes ping isolation failures return code `1`. Cleanup relies on namespace helper state and manual veth deletion.

## Test/Build Signals
A passing run reports all section checks as `[ OK ]` and exits `0`. Missing root, `ip`, or VRF strict mode produces kselftest skip. Any failed ping expectation sets final `ret=1`.
