# Research: sources/linux/tools/testing/selftests/net/forwarding/sch_tbf_prio.sh

## Purpose
This wrapper selects PRIO as the parent qdisc for the shared TBF classful tests. It validates the PRIO-specific variant of TBF under classful scheduling.

## Important APIs/Data Structures
The file sets `QDISC="prio bands"` and sources `sch_tbf_etsprio.sh`. All topology, tests, qdisc installation, and measurement logic is inherited from the sourced driver and `sch_tbf_core.sh`.

## Control Flow
Control is delegated to `sch_tbf_etsprio.sh`, which interprets the `QDISC` string and runs ping, per-class TBF, and root-wrapper TBF tests. This file contributes only the PRIO selection.

## Dependencies
It depends on the shared TBF driver/core and on kernel `tc` support for PRIO and TBF qdiscs.

## Integration Points
This is the PRIO integration selector for a reusable TBF test harness. It allows the same rate measurement path to compare PRIO and ETS parent qdisc behavior.

## Risks
The wrapper has no local validation; incorrect `QDISC` syntax or class handle assumptions in the shared driver affect all behavior. Like the ETS wrapper, it depends on the execution environment resolving `$lib_dir`.

## Test/Build Signals
All signals are inherited from the shared driver: ping reachability and TBF rate checks. There is no standalone build result.
