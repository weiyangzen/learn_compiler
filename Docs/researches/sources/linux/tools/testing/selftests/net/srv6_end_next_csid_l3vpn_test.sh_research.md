# Research: sources/linux/tools/testing/selftests/net/srv6_end_next_csid_l3vpn_test.sh

## Purpose
`srv6_end_next_csid_l3vpn_test.sh` validates SRv6 NEXT-C-SID flavor behavior in an L3 VPN scenario. It tests compressed C-SID forwarding, `End.DT46` decapsulation, dual-stack host VPN connectivity, and validation rules for C-SID container layouts.

## Important APIs and Data Structures
Key constants include `VRF_TID=100`, `LOCALSID_TABLE_ID=90`, underlay `fcf0:0`, host prefixes `cafe` and `10.0.0`, VPN locator `fcff`, `DT46_FUNC=0d46`, `HEADEND_ENCAP=encap.red`, locator-block `LCBLOCK_ADDR=fcbb0000`, and locator-node-function format `0%d00`. `CSID_CONTAINER_CFGS` enumerates valid and invalid `(lblen,nflen)` combinations. Important helpers are `build_ipv6_addr`, `build_csid`, `build_lcnode_func_prefix`, `setup_rt_local_sids`, `__setup_l3vpn`, and `csid_container_cfg_tests`.

## Control Flow
Preflight checks root, required commands, iproute2 NEXT-C-SID support, dummy support, and VRF support. Setup creates four routers and two hosts, fully meshes router veth links, enables IPv4/IPv6 forwarding, creates a VRF on access routers, installs NEXT-C-SID local SID routes with explicit `lblen` and `nflen`, adds locator rules, and installs SRv6 reduced-encap policies for IPv6 single-SID and IPv4 double-SID VPN paths. Runtime tests first verify valid and invalid C-SID container configurations, then router mesh connectivity, host gateway connectivity, and IPv4/IPv6 host VPN connectivity.

## Dependencies
It depends on `lib.sh`, `ip`, `ping`, `sysctl`, `grep`, `cut`, root privileges, network namespaces, veth/dummy/VRF support, SRv6 `flavors next-csid`, `End.DT46`, reduced encapsulation mode, proxy ARP/NDP, and IPv4/IPv6 forwarding.

## Integration Points
The script integrates NEXT-C-SID compressed SID routing with VRF-based dual-stack VPN decapsulation. It also acts as a negative/positive control-plane validator by adding and deleting temporary NEXT-C-SID routes with different locator block and node-function lengths.

## Risks
The generated IPv6 address formatting and C-SID concatenation are central to correctness; small formatting changes can invalidate routes. Expected invalid route additions use iproute2 return code `2`, which could vary for parser versus kernel errors. Setup failures are converted to skip by the cleanup trap while post-setup connectivity failures become test failures.

## Test/Build Signals
Success shows all C-SID config cases accepted or rejected as expected, then router, gateway, and VPN connectivity sections with zero final failures. Skip signals include missing NEXT-C-SID support, missing dummy/VRF support, missing commands, or failed test topology setup.
