# Research: sources/linux/tools/testing/selftests/drivers/net/mlxsw/spectrum/router_scale.sh

## Purpose
This Spectrum-1 wrapper computes route scale targets for the parent router scale test using the KVD `hash_single` partition.

## Important APIs/Data Structures
It sources `../router_scale.sh` and defines `router_get_target(should_fail)`. Normal mode returns 85% of `devlink_resource_size_get kvd hash_single`; overflow mode returns one above the full `hash_single` size.

## Control Flow
The Spectrum-1 scale harness calls the function under each KVD profile and then delegates route creation and validation to the parent router scale implementation.

## Dependencies
It depends on devlink KVD resource reporting and the parent router scale script.

## Integration Points
It reflects Spectrum-1 routing resource accounting, contrasting with Spectrum-2's total-KVD target.

## Risks
The 85% target is a heuristic. Changes in route object cost or KVD partitioning can require target recalibration.

## Test/Build Signals
Expected signals are route programming success at normal target and overflow failure above the partition size.
