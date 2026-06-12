# Research: sources/linux/tools/testing/selftests/net/forwarding/sch_tbf_ets.sh

## Purpose
This small driver selects ETS as the parent classful qdisc for the shared TBF tests. It verifies TBF shaping when TBF qdiscs are attached under ETS classes and when ETS itself is nested under a root TBF.

## Important APIs/Data Structures
The file sets `QDISC="ets bands"` and sources `sch_tbf_etsprio.sh`. All substantive functions and tests come from that shared driver and from `sch_tbf_core.sh`.

## Control Flow
Execution is delegated immediately to `sch_tbf_etsprio.sh`, which reads `QDISC`, derives the qdisc type, declares `ALL_TESTS`, sets up the topology, and runs the TBF cases. This file only chooses the ETS variant.

## Dependencies
It depends on `sch_tbf_etsprio.sh`, `sch_tbf_core.sh`, `lib.sh`, and kernel `tc` support for ETS and TBF qdiscs.

## Integration Points
It is an integration selector that reuses a generic PRIO/ETS test driver for the ETS-specific class hierarchy. The actual integration with traffic and counters is in the sourced files.

## Risks
Because it only sets `QDISC`, any mismatch in expected ETS command syntax in `sch_tbf_etsprio.sh` affects this variant. The file is also sensitive to `lib_dir` being set by the execution environment or default shell context.

## Test/Build Signals
Signals are inherited from `sch_tbf_etsprio.sh`: ping success and TBF rate checks. The file itself has no independent build or test output.
