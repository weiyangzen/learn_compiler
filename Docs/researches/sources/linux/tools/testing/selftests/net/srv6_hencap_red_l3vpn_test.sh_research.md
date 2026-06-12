# Research: sources/linux/tools/testing/selftests/net/srv6_hencap_red_l3vpn_test.sh

## Purpose

`srv6_hencap_red_l3vpn_test.sh` tests SRv6 `H.Encaps.Red` behavior for L3 VPN services. It verifies reduced SRv6 encapsulation for both one-segment policies, where no SRH is emitted, and multi-segment policies, where the first SID is placed in the outer IPv6 destination address and the remaining SIDs stay in the SRH.

## Important APIs and Data Structures

The script's core helpers are `create_router`, `create_host`, `add_link_rt_pairs`, `setup_rt_networking`, `setup_rt_local_sids`, `__setup_rt_policy`, `setup_rt_policy_ipv6`, `setup_rt_policy_ipv4`, `setup_hs`, and `setup`. Connectivity and isolation checks are implemented through `check_rt_connectivity`, `check_hs_ipv6_connectivity`, `check_hs_ipv4_connectivity`, `check_and_log_hs_connectivity`, `check_and_log_hs_isolation`, `router_tests`, `host2gateway_tests`, `host_vpn_tests`, and `host_vpn_isolation_tests`.

The important state is held in namespace lists `ROUTERS` and `HOSTS`, VRF constants `VRF_TID`, `VRF_DEVNAME`, `RT2HS_DEVNAME`, local SID table `LOCALSID_TABLE_ID`, network prefixes `IPv6_RT_NETWORK`, `IPv6_HS_NETWORK`, `IPv4_HS_NETWORK`, and SRv6 function IDs `END_FUNC` and `DT46_FUNC`. `HAS_TUNSRC` records whether the running kernel/iproute2 supports setting the SRv6 tunnel source.

## Control Flow

After root and command checks, the script verifies iproute2 SRv6 support and VRF support, probes tunnel-source support, and then creates four router namespaces plus four host namespaces. Router setup assigns underlay IPv6 links, enables forwarding, installs local SID actions for `End` and `End.DT46`, and programs SRv6 policy routes for IPv4/IPv6 VPN paths. Host setup creates VRF-backed access links with IPv4 and IPv6 addresses.

The test sequence first verifies router underlay reachability, then host-to-gateway reachability, then VPN connectivity between the intended host pairs, and finally isolation between hosts that should not share a VPN. Each check is logged through the local pass/fail accounting functions and cleanup runs on exit.

## Dependencies

The script depends on `lib.sh`, root privileges, `ip`, `ping`, `sysctl`, `grep`, veth, VRF devices, IPv6 forwarding, Linux SRv6 `seg6`/`seg6local`, `End`, `End.DT46`, and `encap.red` support. It also depends on iproute2 accepting the specific `encap seg6 mode encap.red segs ...` and `encap seg6local action ...` forms used by the setup helpers.

## Integration Points

The script is part of the networking kselftests and directly exercises the SRv6 lwtunnel and seg6local code paths through iproute2. It integrates with VRF route-table lookup for tenant isolation and with the common selftest namespace helpers from `lib.sh`.

## Risks

False failures can come from missing SRv6 kernel options, older iproute2 syntax, slow neighbor discovery, or leftover namespaces if cleanup is interrupted. The policy matrix is large enough that a route installed in the wrong table can make connectivity pass while isolation fails, or vice versa. Optional tunnel-source support changes part of the setup path and needs careful interpretation when comparing runs across kernels.

## Test and Build Signals

The file is not compiled. Runtime signals are skip messages for missing tools/features, per-test `[ OK ]` and `[FAIL]` lines, final pass/fail totals, ping success for expected VPN paths, ping failure for isolation checks, and the final kselftest exit code.
