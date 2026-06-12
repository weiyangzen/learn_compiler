# Research: sources/linux/tools/testing/selftests/drivers/net/mlxsw/spectrum-2/router_scale.sh

## Purpose
This Spectrum-2 wrapper supplies route scale targets for the shared router scale test using total KVD size.

## Important APIs/Data Structures
It sources `../router_scale.sh` and defines `router_get_target(should_fail)`. Normal mode uses 85% of `devlink_resource_size_get kvd`; overflow mode uses `kvd + 1`.

## Control Flow
The resource scale harness calls the target function after setup and delegates actual route programming to the parent router scale script.

## Dependencies
It depends on devlink KVD resource reporting and the parent router scale implementation.

## Integration Points
It adapts router scale testing to Spectrum-2's KVD accounting, which differs from Spectrum-1's hash-single target.

## Risks
The 85% target is a heuristic to avoid exact-capacity fragility. Changes in route resource consumption can make the target too aggressive or too conservative.

## Test/Build Signals
Expected signals are successful route installation at the computed normal target and failure beyond total KVD capacity.
