# Research: sources/linux/tools/testing/selftests/drivers/net/mlxsw/sch_tbf_root.sh

## Purpose
This wrapper runs the generic root TBF scheduler selftest for mlxsw in hardware-only mode. It focuses on root-level TBF offload behavior.

## Important APIs/Data Structures
The local `sch_tbf_pre_hook` calls `bail_on_lldpad`, `TCFLAGS=skip_sw` requests hardware offload, and the generic implementation is sourced from forwarding `sch_tbf_root.sh`.

## Control Flow
The script performs no local topology or test registration. It defines the pre-hook and offload flag, then delegates execution to the shared root TBF test script.

## Dependencies
Dependencies are the forwarding root TBF script, `tc`, mlxsw qdisc offload support, and absence of conflicting lldpad DCB management.

## Integration Points
The integration point is the variable/hook contract with the generic TBF test. This file makes the generic suite run as a driver-specific selftest.

## Risks
Any changes in the generic script's hook names or flag handling would affect this wrapper. Because `skip_sw` is strict, unsupported hardware or kernel configuration fails during setup.

## Test/Build Signals
The meaningful signals are qdisc setup success, traffic shaping behavior from the sourced test, and final kselftest status.
