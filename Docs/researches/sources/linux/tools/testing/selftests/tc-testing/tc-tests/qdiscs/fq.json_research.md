# Research: sources/linux/tools/testing/selftests/tc-testing/tc-tests/qdiscs/fq.json

## Purpose

This file contains 19 tests for the Fair Queue qdisc, `fq`. It validates default creation, queue and flow limits, quantum settings, pacing-related parameters, CE threshold and horizon options, deletion, replacement, change, and packet-driven limit trimming.

## Important APIs/Data Structures

The JSON array uses standard tc-testing fields, category `qdisc/fq`, and mostly requires `nsPlugin`; the trimming test also requires `scapyPlugin`. Commands exercise `tc qdisc add|del|replace|change ... fq` with `limit`, `flow_limit`, `quantum`, `initial_quantum`, `maxrate`, `nopacing`, `refill_delay`, `low_rate_threshold`, `orphan_mask`, `timer_slack`, `ce_threshold`, `horizon`, and `horizon_cap`.

## Control Flow

Creation tests install FQ as root on `$DUMMY`, verify options, and remove it. One test expects exit code `2` for an invalid `initial_quantum` value. Later tests seed an existing FQ qdisc for delete, replace, or change operations. The Scapy-backed trimming case sends traffic to confirm limit enforcement.

## Dependencies

The suite requires kernel `sch_fq`, `tc`, `$DUMMY`, namespace setup, and Scapy for the runtime limit test. Timing and rate options depend on consistent parser and display support in iproute2.

## Integration Points

These tests connect qdisc option parsing to FQ's pacing and fairness configuration. The packet-driven case integrates with runtime enqueue/drop behavior, while mutation cases exercise generic qdisc replacement and change paths.

## Risks

Pacing options have many units and defaults, making output matching fragile. The invalid `initial_quantum` case is a guard against overflow or range validation regressions. Runtime trimming can fail because of packet injection rather than static parser behavior.

## Test/Build Signals

Passing results show FQ accepts supported tuning knobs, rejects out-of-range initial quantum, can be deleted and reconfigured, and trims queues under load. Failures indicate missing `sch_fq`, parser or validation drift, Scapy issues, or queue-management regressions.
