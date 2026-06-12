# Research: sources/linux/tools/testing/selftests/drivers/net/mlxsw/spectrum-2/tc_police_scale.sh

## Purpose
This Spectrum-2 wrapper sets the target count for tc police scale testing.

## Important APIs/Data Structures
It sources `../tc_police_scale.sh` and defines `tc_police_get_target(should_fail)`, returning the hardware policer capacity or one above it according to devlink resources.

## Control Flow
The scale harness uses the target to run the parent setup, create flower rules with police actions, validate offload counts, and clean up.

## Dependencies
It depends on parent tc police scale logic, devlink resource size reporting, and tc police offload support.

## Integration Points
This wrapper is the Spectrum-2 target adapter for common police scale testing.

## Risks
If policer resource accounting differs from one policer per generated rule, the target can become inaccurate.

## Test/Build Signals
Expected signals are all generated police rules offloaded at target and insertion failure at target plus one.
