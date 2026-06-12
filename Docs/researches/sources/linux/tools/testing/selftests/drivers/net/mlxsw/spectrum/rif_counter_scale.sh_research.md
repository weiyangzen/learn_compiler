# Research: sources/linux/tools/testing/selftests/drivers/net/mlxsw/spectrum/rif_counter_scale.sh

## Purpose
This Spectrum-1 wrapper computes RIF counter scale targets by combining available RIF capacity and counter/KVD capacity.

## Important APIs/Data Structures
It sources `../rif_counter_scale.sh` and defines `rif_counter_get_target(should_fail)`. It reads `rifs`, RIF occupancy, and `counters rif`, dividing counter slots by twenty to account for ingress and egress counters at ten slots each.

## Control Flow
The target is the lower of remaining RIFs and counter-derived capacity. If overflow cannot be meaningfully tested because RIFs are limiting, the wrapper returns zero for that overflow case.

## Dependencies
It depends on devlink resource helpers and the parent RIF counter scale test.

## Integration Points
This adapter feeds hardware-specific capacity into the Spectrum-1 resource scale harness.

## Risks
The resource-to-counter formula is driver-specific and can go stale. Existing RIF occupancy changes the returned target.

## Test/Build Signals
Signals are successful counter-backed RIF creation up to target and expected failure at target plus one when not skipped.
