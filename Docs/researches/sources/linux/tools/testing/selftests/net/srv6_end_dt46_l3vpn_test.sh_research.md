# Research: sources/linux/tools/testing/selftests/net/srv6_end_dt46_l3vpn_test.sh

## Purpose
`srv6_end_dt46_l3vpn_test.sh` validates SRv6 `End.DT46` decapsulation for dual-stack IPv4/IPv6 L3 VPNs. It proves that two tenants can carry both IPv4 and IPv6 traffic through one SRv6 tunnel per direction while remaining isolated from each other.

## Important APIs and Data Structures
Key constants are `LOCALSID_TABLE_ID=90`, router underlay prefix `fd00`, host prefixes `cafe` and `10.0.0`, and VPN locator `fc00`. Major functions are `setup_rt_networking`, `setup_hs`, `setup_vpn_config`, `check_hs_ipv6_connectivity`, `check_hs_ipv4_connectivity`, `router_tests`, `host2gateway_tests`, `host_vpn_tests`, and `host_vpn_isolation_tests`.

## Control Flow
The script checks root, `ip`, and VRF support, cleans stale topology, then creates two router namespaces and four host namespaces. It assigns dual-stack host links, creates tenant VRFs `vrf-100` and `vrf-200`, enables proxy ARP/NDP, installs SRv6 encap routes for IPv4 and IPv6 host /32 or /128 destinations, installs `End.DT46 vrftable` local SID routes in table 90, and adds locator rules. Tests first validate router underlay reachability, then host-to-gateway connectivity, same-tenant VPN connectivity, and cross-tenant isolation for both protocols.

## Dependencies
It depends on `lib.sh`, root privileges, `ip`, `modprobe`, VRF strict mode, network namespaces, veth devices, IPv4/IPv6 forwarding, proxy ARP/NDP, SRv6 `seg6` encap, `seg6local action End.DT46`, and `ping`.

## Integration Points
The script is a kselftest shell scenario using common namespace helpers. It integrates SRv6 local SID table lookup with Linux VRF tables and validates the combined forwarding behavior through end-to-end ping checks.

## Risks
The topology is large and mutates global namespace/device state. Any missing SRv6, VRF, or iproute2 feature can turn setup failures into skips or hard failures depending on when they occur. The isolation checks expect ping to return `1`; different ping failure codes could make a correct isolation failure look like a test failure.

## Test/Build Signals
Success prints test sections and a final passed/failed count with zero failures. Skip signals include non-root, missing `ip`, or missing `/proc/sys/net/vrf/strict_mode`. A nonzero final `ret` indicates failed connectivity or isolation checks.
