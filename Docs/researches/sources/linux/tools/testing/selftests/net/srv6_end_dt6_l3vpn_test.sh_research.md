# Research: sources/linux/tools/testing/selftests/net/srv6_end_dt6_l3vpn_test.sh

## Purpose
`srv6_end_dt6_l3vpn_test.sh` validates SRv6 `End.DT6` behavior for IPv6 L3 VPN services. It confirms that IPv6 tenants can communicate across an IPv6 SRv6 underlay while different tenants remain isolated.

## Important APIs and Data Structures
Key constants include `LOCALSID_TABLE_ID=90`, router underlay prefix `fd00`, host prefix `cafe`, and VPN locator `fc00`. The main setup functions are `setup_rt_networking`, `setup_hs`, and `setup_vpn_config`; validation functions cover router reachability, host gateway reachability, same-tenant VPN reachability, and cross-tenant isolation.

## Control Flow
The script creates two router namespaces and four host namespaces, disables DAD, creates tenant VRFs, enables IPv6 forwarding and proxy NDP, installs proxy neighbor entries for remote hosts, adds SRv6 encap routes for remote IPv6 host addresses, and configures `End.DT6 vrftable` routes in the local SID table. It then runs ping-based connectivity and isolation test groups.

## Dependencies
It depends on `lib.sh`, root privileges, `ip`, `modprobe vrf`, VRF strict mode, IPv6 forwarding, proxy NDP, SRv6 encap, `seg6local action End.DT6`, veth/network namespaces, and `ping`.

## Integration Points
The test combines Linux VRF table lookups with SRv6 `End.DT6` decapsulation and policy routing to table 90. It is a shell-driven kselftest scenario using iproute2 as the control plane.

## Risks
IPv6 DAD, proxy NDP, or route rule failures can prevent host reachability even if SRv6 itself is correct. The same IPv6 host prefix is reused across tenants, so VRF strict mode is essential. Timing and ping return-code assumptions affect isolation checks.

## Test/Build Signals
Success is a final passed count with no failed tests and exit `0`. Skip conditions include non-root, missing `ip`, or absent VRF strict mode sysctl. Failures are printed per connectivity check and reflected in the final exit code.
