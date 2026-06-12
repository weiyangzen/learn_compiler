# Research: sources/linux/tools/testing/selftests/bpf/prog_tests/xdp_vlan.c

## Purpose
Tests XDP VLAN header change/removal with TC egress VLAN push so two namespaces can communicate despite asymmetric VLAN configuration.

## Important APIs/Data Structures
Uses `test_xdp_vlan` skeleton, network namespace names with thread IDs, veth device `veth0`, VLAN ID 4011, `bpf_xdp_attach`, `bpf_tc_hook_create`, `bpf_tc_attach`, `bpf_tc_detach`, and ping-based validation.

## Control Flow
`setup_network()` creates two namespaces, a veth pair, disables VLAN offloads, configures IP on NS1 plain veth and NS2 VLAN subinterface, and confirms ping initially fails. `xdp_vlan()` attaches the chosen XDP program and TC egress program in NS1, then pings both directions. `test_xdp_vlan_change()` and `test_xdp_vlan_remove()` run default, driver, and SKB flag variants.

## Dependencies
Depends on netns, veth, VLAN devices, ethtool, ping, TC, `network_helpers.h`, and `test_xdp_vlan.skel.h`.

## Integration Points
Integrates XDP VLAN header manipulation with TC VLAN push and Linux VLAN device behavior.

## Risks
Driver-mode XDP support on veth and VLAN offload settings are critical. Ping-based validation depends on network setup and cleanup reliability.

## Test/Build Signals
Success includes initial unreachable asymmetric VLAN setup, successful XDP/TC attachment, and successful pings in both directions for each mode.
