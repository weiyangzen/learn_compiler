# Research: sources/linux/tools/testing/selftests/net/srv6_hl2encap_red_l2vpn_test.sh

## Purpose

`srv6_hl2encap_red_l2vpn_test.sh` validates SRv6 `H.L2Encaps.Red` for an L2 VPN carried across an IPv6 SRv6 provider network. It checks that Ethernet frames containing IPv4 or IPv6 traffic are encapsulated with reduced SRv6 policy encoding and decapsulated by `End.DX2` onto the destination access link.

## Important APIs and Data Structures

Topology creation and configuration are handled by `create_router`, `create_host`, `add_link_rt_pairs`, `setup_rt_networking`, `setup_rt_local_sids`, `__setup_rt_policy`, `setup_rt_policy_ipv6`, `setup_rt_policy_ipv4`, `setup_decap`, `setup_hs`, `set_mac_address`, `set_host_l2peer`, `setup_l2vpn`, and `setup`. Test helpers include `check_rt_connectivity`, `check_hs_ipv6_connectivity`, `check_hs_ipv4_connectivity`, `check_and_log_hs2gw_connectivity`, `check_and_log_hs_connectivity`, `router_tests`, `host2gateway_tests`, and `host_vpn_tests`.

Important constants include `DUMMY_DEVNAME`, `RT2HS_DEVNAME`, `HS_VETH_NAME`, `LOCALSID_TABLE_ID`, `IPv6_RT_NETWORK`, `IPv6_HS_NETWORK`, `IPv4_HS_NETWORK`, `VPN_LOCATOR_SERVICE`, `MAC_PREFIX`, `END_FUNC`, and `DX2_FUNC`. The host access model is L2-oriented: MAC addresses and static L2 peer entries matter in addition to IP addresses.

## Control Flow

The script checks root privileges and required commands, verifies iproute2 SRv6 support, and verifies dummy device support. Setup creates four router namespaces and two host namespaces, wires the router mesh, programs IPv6 underlay routes, installs `End` and `End.DX2` local SIDs, configures reduced L2 encapsulation policies in both directions, sets host MAC addresses, and installs static neighbor/L2 peer state needed for deterministic pings.

Runtime tests first check router-to-router underlay reachability, then host-to-gateway reachability, then host-to-host IPv4 and IPv6 traffic through the L2 VPN. Results are accumulated by `log_test` and summarized by `print_log_test_results`; `cleanup` deletes the namespaces on exit.

## Dependencies

The script uses `lib.sh`, root privileges, `ip`, `ping`, `sysctl`, `grep`, dummy devices, veth, IPv6 forwarding, Linux SRv6 local SID support, and iproute2 support for `H.L2Encaps.Red` and `End.DX2`. It assumes the Linux SRv6 L2 path supports Ethernet frames carrying IPv4/IPv6 traffic as described in the file header.

## Integration Points

This selftest integrates with the SRv6 lwtunnel transmit path, the seg6local L2 decapsulation path, namespace networking, and static neighbor handling. It also follows the same kselftest logging and cleanup style as the related SRv6 L3 scripts.

## Risks

L2 VPN behavior is sensitive to MAC address setup, neighbor state, and dummy/macvtap-like device support. A failure in underlay routing can appear as a VPN failure, while a missing static peer entry can make only one address family fail. Kernel or iproute2 changes to L2 SRv6 action names would cause early skips or setup failures.

## Test and Build Signals

The script has no build step. Runtime signals are command/feature skip messages, logged router and host connectivity results, IPv4 and IPv6 ping success across the L2 VPN, final pass/fail counters, and kselftest-compatible exit status.
