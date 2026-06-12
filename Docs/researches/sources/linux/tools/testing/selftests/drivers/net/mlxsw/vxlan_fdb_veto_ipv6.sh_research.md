# Research: sources/linux/tools/testing/selftests/drivers/net/mlxsw/vxlan_fdb_veto_ipv6.sh

## Purpose
This wrapper runs the VXLAN FDB veto tests with IPv6 VXLAN parameters.

## Important APIs/Data Structures
It sets IPv6 local and remote addresses, IPv6 zero-checksum flags, and an IPv6 multicast group, then sources `vxlan_fdb_veto.sh`.

## Control Flow
The wrapper exports the IPv6 variables before sourcing the parent veto script. The parent then performs setup, runs create/replace/append/changelink veto tests, and cleans up.

## Dependencies
It depends on `vxlan_fdb_veto.sh`, IPv6 VXLAN support, and bridge FDB operations.

## Integration Points
This file adapts the shared FDB veto test to IPv6 without duplicating logic.

## Risks
All risks from the parent apply. IPv6 zero-checksum requirements are stricter, so unsupported kernel/device settings can fail setup before veto checks.

## Test/Build Signals
Signals are inherited from the parent: invalid FDB/link operations fail and include mlxsw extack text.
