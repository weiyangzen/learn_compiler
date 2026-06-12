# Research: sources/linux/tools/testing/selftests/drivers/net/mlxsw/spectrum-2/port_scale.sh

## Purpose
This wrapper supplies Spectrum-2 physical-port scale targets for the shared port scale test.

## Important APIs/Data Structures
It sources `../port_scale.sh` and defines `port_get_target(should_fail)`, reading `physical_ports` via `devlink_resource_size_get`.

## Control Flow
The scale harness sources this wrapper, obtains a target count, and runs the parent port setup/test/cleanup functions for normal and overflow cases.

## Dependencies
It depends on devlink resource reporting and the parent `port_scale.sh`.

## Integration Points
This is the Spectrum-2 capacity adapter for the common port scale machinery.

## Risks
The target assumes the devlink physical port resource matches available test ports and simulated entities. Parent code handles actual resource creation.

## Test/Build Signals
Signals are inherited: pass at `physical_ports` and expected failure at `physical_ports + 1`.
