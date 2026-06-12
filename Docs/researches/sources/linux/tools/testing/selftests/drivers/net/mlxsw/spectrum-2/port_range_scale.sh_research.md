# Research: sources/linux/tools/testing/selftests/drivers/net/mlxsw/spectrum-2/port_range_scale.sh

## Purpose
This Spectrum-2 wrapper provides the target for port-range register scale testing. It checks normal capacity and overflow based on the devlink `port_range_registers` resource.

## Important APIs/Data Structures
It sources `../port_range_scale.sh` and defines `port_range_get_target(should_fail)`, returning resource size or size plus one.

## Control Flow
The scale harness calls this function after setup to choose how many port-range entries the parent test should create.

## Dependencies
It depends on the parent port-range scale script and devlink resource helpers.

## Integration Points
It integrates ASIC-specific capacity into the shared resource-scale loop for Spectrum-2.

## Risks
Resource occupancy changes after setup can affect the actual safe target, although the harness refreshes targets after setup.

## Test/Build Signals
Expected signals are successful programming at resource size and rejected programming at one above the resource size.
