# Research: sources/linux/tools/testing/selftests/drivers/net/mlxsw/vxlan_ipv6.sh

## Purpose
This wrapper runs the main VXLAN sanitization and offload indication suite using IPv6 addresses and IPv6-specific checksum validation.

## Important APIs/Data Structures
It sets `ADDR_FAMILY=ipv6`, IPv6 local IPs, prefix length `128`, UDP zero-checksum flags, IPv6 multicast address, and `IP_FLAG="-6"`. It defines IPv6-only sanitization tests for learning and zero-checksum settings.

## Control Flow
The wrapper defines IPv6 overrides and additional tests, sets `ALL_TESTS`, then sources `vxlan.sh`. The sourced parent uses the overridden variables and includes the wrapper's IPv6-specific test functions in its run.

## Dependencies
It depends on `vxlan.sh`, IPv6 VXLAN support, bridge/VXLAN commands, and mlxsw offload indication.

## Integration Points
This file adapts the generic VXLAN suite to IPv6 and injects IPv6-specific invalid-configuration checks.

## Risks
Ordering matters: variables and functions must be defined before sourcing the parent. IPv6 zero-checksum behavior is required for expected valid configurations.

## Test/Build Signals
Signals include rejected IPv6 learning and checksum-invalid devices, plus all inherited VXLAN offload indication and VLAN-aware checks.
