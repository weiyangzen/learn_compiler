# Research: sources/linux/tools/testing/selftests/drivers/net/mlxsw/spectrum-2/rif_mac_profile_scale.sh

## Purpose
This Spectrum-2 wrapper sets targets for RIF MAC profile scale testing.

## Important APIs/Data Structures
It sources `../rif_mac_profile_scale.sh` and defines `rif_mac_profile_get_target(should_fail)`. The target is `devlink_resource_size_get rif_mac_profiles`, or one above that for overflow testing.

## Control Flow
The parent scale harness calls `rif_mac_profile_get_target` for normal and overflow modes, then invokes parent setup/test/cleanup functions.

## Dependencies
It depends on the parent RIF MAC profile scale implementation and devlink resource helpers.

## Integration Points
This file binds Spectrum-2 target sizing to the common scale framework.

## Risks
As a thin wrapper, it inherits risks from parent test logic and devlink capacity reporting. Incorrect `rif_mac_profiles` capacity reporting causes false overflow or false success expectations.

## Test/Build Signals
Signals are creation at capacity and rejection beyond capacity as logged by the resource scale harness.
