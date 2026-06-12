# Research: sources/linux/tools/testing/selftests/drivers/net/mlxsw/vxlan.sh

## Purpose
This selftest validates mlxsw VXLAN configuration sanitization and offload indication for IPv4 VXLAN devices, including VLAN-aware bridge scenarios.

## Important APIs/Data Structures
The file defines many sanitization helpers for single and multiple VXLAN devices, offload indication setup/teardown functions, FDB offload check helpers, and VLAN-aware variants. It uses environment defaults for address family, local IPs, prefix length, UDP checksum flags, multicast IP, and `IP_FLAG`.

## Control Flow
Setup maps two ports and brings them up. Sanitization tests create valid and invalid VXLAN configurations and verify whether port enslavement or device setup succeeds. Offload indication tests create bridges, VXLAN devices, FDB entries, and local decap routes, then mutate devices, addresses, bridges, ports, VLAN mappings, and FDB entries while checking offload flags.

## Dependencies
It sources forwarding `lib.sh` and uses `ip`, `bridge`, busywait helpers, FDB output parsing, VXLAN, bridge, VLAN, and mlxsw offload indication support.

## Integration Points
`vxlan_ipv6.sh` sources this file after overriding address-family variables and adding IPv6-only tests. The script integrates bridge FDB state, VXLAN self entries, local routes, and driver offload flags.

## Risks
The script is stateful and complex; failures can leave bridges, VXLAN devices, or local addresses behind if cleanup does not run. Offload indication checks depend on timely driver updates.

## Test/Build Signals
Signals are accepted valid configurations, rejected invalid configurations, expected offload flag presence or absence in `bridge fdb` and route output, and final kselftest status.
