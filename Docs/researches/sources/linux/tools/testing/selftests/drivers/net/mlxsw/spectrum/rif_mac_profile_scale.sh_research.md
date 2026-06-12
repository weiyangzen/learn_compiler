# Research: sources/linux/tools/testing/selftests/drivers/net/mlxsw/spectrum/rif_mac_profile_scale.sh

## Purpose
This Spectrum-1 wrapper supplies targets for the RIF MAC profile scale test.

## Important APIs/Data Structures
It sources `../rif_mac_profile_scale.sh` and defines `rif_mac_profile_get_target(should_fail)`. The target is `devlink_resource_size_get rif_mac_profiles`, or one above it for overflow.

## Control Flow
The resource scale harness calls the target function under each profile, then executes parent setup, test, optional traffic, and cleanup functions.

## Dependencies
It depends on parent RIF MAC profile scale code and devlink resource helpers.

## Integration Points
This file is the Spectrum-1 capacity adapter for a shared mlxsw scale module.

## Risks
Thin-wrapper risks dominate: if parent assumptions, devlink resource naming, or `rif_mac_profiles` capacity reporting changes, the wrapper target can become wrong.

## Test/Build Signals
Signals are normal target success and overflow target rejection reported by the harness.
