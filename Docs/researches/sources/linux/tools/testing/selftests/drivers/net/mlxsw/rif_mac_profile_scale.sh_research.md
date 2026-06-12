# Research: sources/linux/tools/testing/selftests/drivers/net/mlxsw/rif_mac_profile_scale.sh

## Purpose
Helper for scale testing the mlxsw `rif_mac_profiles` devlink resource.

## Important APIs and Data Structures
Exports `RIF_MAC_PROFILE_NUM_NETIFS=2`, `rif_mac_profiles_create`, `rif_mac_profile_test`, setup, and cleanup. It batch-creates VLAN netdevices with distinct MAC addresses and IPv4 addresses.

## Control Flow
Callers disable IPv6 on two interfaces, bring them up, call `rif_mac_profile_test count should_fail`, and compare devlink `rif_mac_profiles` occupancy with `count`. Cleanup brings ports down and restores IPv6 sysctls.

## Dependencies
Depends on `ip -b`, `devlink -j resource show`, `jq`, sysctl helpers, and parent selftest check functions.

## Integration Points
Provides reusable mlxsw resource-capacity coverage for RIF MAC profile allocation.

## Risks
MAC generation uses arithmetic values that must stay valid hex for intended counts. IPv6 is disabled to avoid extra link-local RIFs; failing to restore sysctls affects later tests. Batch-created VLANs are not destroyed locally, so harness cleanup/reload is expected.

## Test/Build Signals
Signals are batch creation result and exact resource occupancy. Library file, not standalone.
