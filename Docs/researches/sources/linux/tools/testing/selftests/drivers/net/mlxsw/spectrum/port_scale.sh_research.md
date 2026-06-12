# Research: sources/linux/tools/testing/selftests/drivers/net/mlxsw/spectrum/port_scale.sh

## Purpose
This Spectrum-1 wrapper computes physical port scale targets for the parent port scale test.

## Important APIs/Data Structures
It sources `../port_scale.sh` and defines `port_get_target(should_fail)` using the `physical_ports` devlink resource.

## Control Flow
The scale harness reads the target and invokes parent setup/test/cleanup functions for normal and overflow scenarios.

## Dependencies
It depends on devlink resource reporting and the parent port scale implementation.

## Integration Points
It adapts shared port scale testing to Spectrum-1 resource names and capacity.

## Risks
If available test ports differ from the resource size, the parent script must compensate. This wrapper does not inspect live port inventory.

## Test/Build Signals
Signals are normal success at `physical_ports` and overflow rejection at `physical_ports + 1`.
