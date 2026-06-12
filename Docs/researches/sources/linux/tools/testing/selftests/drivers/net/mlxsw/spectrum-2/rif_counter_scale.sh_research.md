# Research: sources/linux/tools/testing/selftests/drivers/net/mlxsw/spectrum-2/rif_counter_scale.sh

## Purpose
This Spectrum-2 wrapper computes scale targets for RIF counter testing. It accounts for both available RIFs and counter capacity.

## Important APIs/Data Structures
It sources `../rif_counter_scale.sh` and defines `rif_counter_get_target(should_fail)`. It reads `rifs`, RIF occupancy, and `counters rif`; each RIF consumes ingress and egress counters, with ten KVD slots per counter.

## Control Flow
The target is the minimum of remaining RIF capacity and derived counter capacity. Overflow testing is skipped by returning zero if counters exceed available RIFs and an overflow case would be meaningless.

## Dependencies
It depends on devlink resource size and occupancy helpers plus the parent RIF counter scale implementation.

## Integration Points
The wrapper feeds a hardware-aware target into the common resource scale harness.

## Risks
The hard-coded counter-to-KVD calculation must match driver accounting. Existing RIF occupancy changes the target and can make overflow cases unavailable.

## Test/Build Signals
Normal mode should create target RIF counters successfully. Overflow mode should fail at target plus one unless skipped with target zero.
