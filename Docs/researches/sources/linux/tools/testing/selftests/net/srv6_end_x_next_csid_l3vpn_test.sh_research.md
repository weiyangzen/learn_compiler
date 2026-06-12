# Research: sources/linux/tools/testing/selftests/net/srv6_end_x_next_csid_l3vpn_test.sh

## Purpose

`srv6_end_x_next_csid_l3vpn_test.sh` validates Linux SRv6 `End.X` behavior with the `NEXT-C-SID` flavor in an IPv4/IPv6 L3 VPN topology. It builds two hosts and four SRv6 routers, then checks that compressed SID containers advance correctly both when all segments fit in one C-SID container and when the active C-SID must advance to a regular SID from the SRH.

## Important APIs and Data Structures

The main shell APIs are the topology and SRv6 programming helpers: `create_router`, `create_host`, `add_link_rt_pairs`, `setup_rt_networking`, `build_ipv6_addr`, `build_csid`, `build_lcnode_func_prefix`, `set_end_x_nextcsid`, `set_end_x_ll_nextcsid`, `set_underlay_sids_reachability`, `setup_rt_local_sids`, `__setup_l3vpn`, `setup_ipv4_vpn_2sids`, `setup_ipv6_vpn_1sid`, `setup_hs`, and `setup`. Validation helpers include `check_rt_connectivity`, `check_hs_ipv6_connectivity`, `check_hs_ipv4_connectivity`, `rt_x_nextcsid_end_x_behavior_test`, and `csid_container_cfg_tests`.

Important constants encode the SRv6 control plane: `LCBLOCK_ADDR`, `LCBLOCK_BLEN`, `LCNODEFUNC_FMT`, `LCNODEFUNC_BLEN`, `DT46_FUNC`, `HEADEND_ENCAP=encap.red`, `CSID_CNTR_PREFIX`, and the local SID table IDs. The logical data model is held in router/host IDs, namespace names, generated C-SIDs, local SID prefixes, VRF table `100`, and the local SID table `90`.

## Control Flow

The script first performs root/tool/feature checks for `ip`, `ping`, `sysctl`, `grep`, `cut`, dummy interfaces, VRF support, and iproute2 SRv6 support. Setup creates router and host namespaces, wires router-to-router and router-to-host veth links, assigns IPv6 underlay addresses, configures forwarding, installs SRv6 local SID routes, and sets up two VPN policies: an IPv6 single-C-SID-container path and an IPv4 two-SID path.

After setup, router tests verify underlay reachability, host-to-gateway tests confirm direct access to ingress routers, host VPN tests run IPv4 and IPv6 pings through the SRv6 policies, and specific NEXT-C-SID tests inspect packet/route counters to confirm `End.X` advancement and C-SID container parsing. Cleanup removes all created namespaces through `lib.sh`.

## Dependencies

The script depends on `lib.sh` for kselftest exit codes and namespace helpers, root privileges, `iproute2` with SRv6 `seg6local` flavor support, `ping`, `sysctl`, `grep`, `cut`, the Linux SRv6 stack, VRF support, dummy netdev support, veth, and IPv6 forwarding. It assumes the kernel accepts `End.X` with `flavors next-csid` and supports reduced encapsulation (`encap.red`).

## Integration Points

This is a kselftest net script intended to run from `tools/testing/selftests/net`. It integrates with the kernel SRv6 local SID implementation, lwtunnel encapsulation, VRF route tables, and iproute2's SRv6 CLI. It also shares test conventions and helper functions with neighboring SRv6 scripts in this directory.

## Risks

The test is sensitive to iproute2 syntax changes, kernel support for the draft NEXT-C-SID format, routing-table and namespace cleanup failures, and timing-sensitive ping checks. The C-SID address construction helpers are dense; mistakes in bit lengths or string formatting can produce valid-looking but semantically wrong routes. Because it programs multiple namespaces and routes, partial setup failures can cascade into misleading connectivity failures.

## Test and Build Signals

There is no compilation step for this shell script. Runtime signals are kselftest skip on missing root/tools/features, `[ OK ]` or `[FAIL]` logs per ping/counter check, final passed/failed counts, successful namespace cleanup, and exit status `0`, `1`, or `ksft_skip`.
