# Research: sources/linux/tools/testing/selftests/drivers/net/mlxsw/devlink_trap_control.sh

## Purpose
This large mlxsw selftest verifies that registered devlink control-packet traps fire for the correct packet types and conditions. It covers L2 control protocols, multicast control traffic, routing exceptions, routing protocols, router-alert packets, PTP, flow sample/trap actions, and EAPOL.

## Important APIs and Data Structures
`ALL_TESTS` lists individual trap cases. The topology is two VRF hosts connected through two router ports with IPv4 and IPv6 addressing. Helpers craft packets with mausezahn and call `devlink_trap_stats_test` with the human-readable name and trap name. Payload builders generate LACP, LLDP, MLD, ICMPv6, router-alert, and EAPOL frame bytes.

## Control Flow
Setup configures VRFs, enables forwarding, assigns addresses to router ports, and installs host default routes. Each test crafts one or more packets expected to trigger a specific control trap, then the devlink helper validates trap statistic increments. Some tests add temporary neighbors, routes, dummy devices, or TC filters to create the required forwarding condition, then remove them.

## Dependencies
The test depends on mlxsw hardware, mausezahn, devlink trap statistics, VRF/forwarding support, TC for sample/trap action tests, and helper scripts `lib.sh`, `devlink_lib.sh`, and `mlxsw_lib.sh`. PTP tests are limited to Spectrum-1 by `mlxsw_only_on_spectrum 1`.

## Integration Points
It exercises the mlxsw control-plane trap table across many protocols and forwarding exceptions, connecting generated packet signatures to devlink trap counters. It is a broad regression suite for trap registration and packet classification.

## Risks
Packet crafting is exact and protocol-specific; changes in mausezahn behavior or trap definitions can require updates. Some IPv6 tests use link-local or special multicast destinations and rely on temporary routing/neigh state. The breadth of cases increases runtime and the chance of environmental noise.

## Test and Build Signals
Each case passes when the expected devlink trap statistic increments for the crafted packet. Failures are reported through the forwarding/devlink harness, and final script status is `$EXIT_STATUS`.
