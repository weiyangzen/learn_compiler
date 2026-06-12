# Research: sources/linux/tools/testing/selftests/drivers/net/ocelot/basic_qos.sh

## Purpose
This Ocelot switch selftest verifies basic QoS classification from port default priority, VLAN PCP, and trusted/untrusted IP DSCP for IPv4 and IPv6 traffic.

## Important APIs/data structures
It uses four netifs (`h1`, `swp1`, `swp2`, `h2`), stable MACs, and fixed host addresses. Helpers create host interfaces, VLAN interfaces with ingress/egress QoS maps, a bridge, DSCP-to-ToS conversion, default priority query via `dcb`, and `run_test` based on Ocelot ethtool per-TC counters such as `rx_green_prio_N`.

## Control flow
Setup prepares VRF, host interfaces, and bridge. Tests set DCB default priority, create VLANs and tc skbedit rules, or configure DSCP priority mapping, then send pings and compare `rx_green_prio_*` counter deltas on `swp1` for IPv4 and IPv6. Cleanup removes VLANs, bridge, hosts, and VRF state.

## Dependencies
It sources forwarding `tc_common.sh` and `lib.sh`, requires `dcb`, `ethtool` stats helpers, `tc`, bridge/VLAN support, and an Ocelot hardware topology exposed through `NETIFS`.

## Integration points
The script integrates DCB app configuration, VLAN QoS maps, TC skbedit, bridge forwarding, and Ocelot per-priority hardware counters.

## Risks
It assumes Ocelot counter names `rx_green_prio_${tc}` and enough ping packets to show counter deltas. External traffic on the same counters could interfere with exact threshold checks.

## Test/build signals
`tests_run` logs `test_port_default`, `test_vlan_pcp`, and `test_ip_dscp`; each `run_test` logs IPv4 and IPv6 sub-results through `log_test`.
