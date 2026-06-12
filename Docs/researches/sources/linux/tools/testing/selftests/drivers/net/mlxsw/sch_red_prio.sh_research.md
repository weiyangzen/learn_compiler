# Research: sources/linux/tools/testing/selftests/drivers/net/mlxsw/sch_red_prio.sh

## Purpose
This tiny wrapper runs the ETS RED test matrix with a PRIO root qdisc instead of ETS. It validates that mlxsw RED behavior under PRIO follows the same expectations as under ETS.

## Important APIs/Data Structures
The only local data item is `QDISC=prio`. All functions, tests, backlog constants, and setup/cleanup behavior come from `sch_red_ets.sh` after it is sourced.

## Control Flow
Execution sets the scheduler selector and immediately sources `sch_red_ets.sh`. The sourced file then defines `ALL_TESTS`, installs PRIO as the root qdisc through its generic `$QDISC` variable, and runs the RED core tests.

## Dependencies
It depends entirely on `sch_red_ets.sh` and transitively on `sch_red_core.sh`, `tc`, devlink, mlxsw hardware, and the forwarding selftest framework.

## Integration Points
This file is an ASIC driver test entry point that reuses the RED-under-multiband scheduler implementation without duplicating test functions.

## Risks
Because it inherits all behavior from `sch_red_ets.sh`, future changes to that file affect PRIO coverage too. Any ETS-specific assumption in shared code could accidentally leak into PRIO validation.

## Test/Build Signals
The observable signals are the same as `sch_red_ets.sh`, but log names use PRIO behavior through `QDISC`.
