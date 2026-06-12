# Research: sources/linux/tools/testing/selftests/drivers/net/mlxsw/spectrum-2/vxlan_flooding_ipv6.sh

## Purpose
This Spectrum-2 IPv6 VXLAN flooding test verifies that unknown-unicast flooding across two remote VXLAN endpoints is offloaded and forwards traffic to the expected local and remote destinations.

## Important APIs/Data Structures
`ALL_TESTS` contains `flooding_test` and `NUM_NETIFS=4`. The topology helpers create one host, two router-facing switch ports, and VXLAN devices with IPv6 local and remote addresses. Filter helpers install tc counters to validate flooded packets.

## Control Flow
Setup creates host and switch/router namespaces, configures VXLAN remotes, installs filters, sends traffic for an unknown destination, and checks that expected packets arrive on local and remote paths. Cleanup removes VXLAN, bridge, routes, and filters.

## Dependencies
It sources forwarding `tc_common.sh` and `lib.sh`. It depends on IPv6 VXLAN support, bridge FDB flooding, tc filters, mlxsw offload, and mausezahn or ping traffic from the framework.

## Integration Points
The file is a hardware-generation-specific VXLAN flooding scenario, separate from the top-level generic VXLAN tests. It uses tc counters as an observable integration point for data-plane flooding.

## Risks
IPv6 neighbor discovery, route setup, and tc counter timing can affect results. Spectrum-2 hardware behavior may differ from Spectrum-1 target details.

## Test/Build Signals
The key signal is `flooding_test` passing: expected tc packet counters increment for flooded traffic and cleanup completes.
