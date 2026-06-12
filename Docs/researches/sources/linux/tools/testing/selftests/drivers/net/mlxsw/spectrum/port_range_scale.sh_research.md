# Research: sources/linux/tools/testing/selftests/drivers/net/mlxsw/spectrum/port_range_scale.sh

## Purpose
This Spectrum-1 wrapper provides port-range register capacity targets.

## Important APIs/Data Structures
It sources `../port_range_scale.sh` and defines `port_range_get_target(should_fail)` using `devlink_resource_size_get port_range_registers`.

## Control Flow
The resource scale harness calls this function for each profile and normal/overflow mode, then delegates actual test operations to the parent script.

## Dependencies
It depends on devlink resource size reporting and parent port-range scale logic.

## Integration Points
The wrapper supplies Spectrum-1 target sizing for the shared scale framework.

## Risks
Capacity reporting must remain aligned with driver enforcement. Parent cleanup handles generated state.

## Test/Build Signals
Expected signals are pass at resource size and fail at resource size plus one.
