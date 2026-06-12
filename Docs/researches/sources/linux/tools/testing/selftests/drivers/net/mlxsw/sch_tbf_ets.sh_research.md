# Research: sources/linux/tools/testing/selftests/drivers/net/mlxsw/sch_tbf_ets.sh

## Purpose
This is the mlxsw-specific entry point for generic TBF-under-ETS scheduler tests. It forces hardware offload mode and protects the test from DCB userspace interference.

## Important APIs/Data Structures
The local hook `sch_tbf_pre_hook` calls `bail_on_lldpad`. `TCFLAGS=skip_sw` requests hardware-only tc behavior. The generic implementation is sourced from forwarding `sch_tbf_ets.sh`.

## Control Flow
The script defines the pre-hook, sets `lib_dir`, sets `TCFLAGS`, and sources the generic TBF ETS test. The sourced file owns topology creation, test registration, traffic generation, and teardown.

## Dependencies
Dependencies are the forwarding TBF ETS script, tc qdisc support, mlxsw offload support, and lldpad detection.

## Integration Points
It integrates by providing parameters and a pre-hook expected by the generic forwarding scheduler test. This keeps the mlxsw-specific concern limited to `skip_sw` and DCB guarding.

## Risks
Most behavior is inherited, so compatibility depends on the generic script honoring `TCFLAGS` and `sch_tbf_pre_hook`. If lldpad is active, the test intentionally bails.

## Test/Build Signals
Signals come from the sourced generic test: qdisc setup success, offloaded TBF behavior, traffic shaping observations, and final kselftest exit status.
