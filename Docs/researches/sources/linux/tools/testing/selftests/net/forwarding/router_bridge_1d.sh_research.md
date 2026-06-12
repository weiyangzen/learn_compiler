# Research: sources/linux/tools/testing/selftests/net/forwarding/router_bridge_1d.sh

## Purpose
This test validates L3 routing over two VLAN-unaware 802.1D bridges. It ensures that router interfaces enslaved to separate non-VLAN-filtering bridges can carry independent IPv4 and IPv6 routed paths, and that remastering a router port preserves connectivity.

## Important APIs/Data Structures
The script defines `ALL_TESTS` for baseline pings, `config_remaster`, and repeat pings. `NUM_NETIFS=4` provides two host ports and two router ports. Important objects are host VLAN uppers (`$h1.100`, `$h1.200`), bridge devices `br1` and `br2`, and two routed subnets per address family.

## Control Flow
`setup_prepare` creates the host VLAN devices, prepares router-side bridges, and enables forwarding. `ping_ipv4` and `ping_ipv6` test both bridge paths. `config_remaster` detaches and reattaches a lower router interface to confirm that bridge master changes do not break the routed adjacency.

## Dependencies
It sources `lib.sh` for VLAN, VRF, forwarding, ping, and cleanup helpers. It depends on `ip link` bridge operations, VLAN uppers on host ports, IPv4 and IPv6 routing, and the standard forwarding selftest environment.

## Integration Points
The file connects the Linux bridge master model with router interfaces and host VLAN devices. It covers the non-VLAN-aware complement to the VLAN-filtered router bridge tests, especially integration between bridge enslaving and L3 address retention.

## Risks
Remastering can flush or alter carrier/neighbor state on some drivers, creating transient failures unless `setup_wait` is sufficient. The topology assumes two independent bridge broadcast domains; accidental VLAN leakage or shared lower devices would invalidate the isolation expectations.

## Test/Build Signals
The primary signals are successful IPv4 and IPv6 pings to both routed destinations before and after remastering. The script exits through kselftest `EXIT_STATUS` and has no compile phase.
