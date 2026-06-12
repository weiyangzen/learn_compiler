# Research: sources/linux/tools/testing/selftests/drivers/net/mlxsw/spectrum-2/mirror_gre_scale.sh

## Purpose
This Spectrum-2 wrapper sets the target count for the shared GRE mirror scale test. It uses the device's `span_agents` devlink resource size as the expected capacity.

## Important APIs/Data Structures
The file sources `../mirror_gre_scale.sh` and defines `mirror_gre_get_target(should_fail)`. The target is `devlink_resource_size_get span_agents`, or one above that for overflow testing.

## Control Flow
The parent scale harness sources this file, calls `mirror_gre_get_target`, then invokes setup, test, traffic, and cleanup functions supplied by the parent mirror GRE scale script.

## Dependencies
It depends on devlink resource reporting and the parent mirror GRE scale implementation.

## Integration Points
This wrapper plugs Spectrum-2 capacity discovery into the generic mlxsw scale harness.

## Risks
Incorrect `span_agents` reporting directly changes both normal and overflow expectations. The file contains no local cleanup, so parent cleanup must handle all state.

## Test/Build Signals
Signals are inherited from the parent scale test: successful creation up to the target and failure at target plus one.
