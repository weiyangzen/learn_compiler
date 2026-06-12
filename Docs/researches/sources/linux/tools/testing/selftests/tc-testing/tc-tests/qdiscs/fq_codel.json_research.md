# Research: sources/linux/tools/testing/selftests/tc-testing/tc-tests/qdiscs/fq_codel.json

## Purpose

This file defines 15 tests for the FQ-CoDel qdisc. It checks default creation, queue and memory limits, timing parameters, quantum, ECN control, CE threshold, drop batch size, combined options, replace, change, deletion, class display, and packet-driven limit trimming.

## Important APIs/Data Structures

The JSON array uses standard tc-testing fields. All entries are category `qdisc/fq_codel`; most require `nsPlugin`, and the trimming test also requires `scapyPlugin`. Commands use `tc qdisc add|replace|change|del ... fq_codel` and `tc class show`, with options `limit`, `memory_limit`, `target`, `interval`, `quantum`, `noecn`, `ce_threshold`, and `drop_batch`.

## Control Flow

Most cases install FQ-CoDel on `$DUMMY`, verify output, and remove it. Mutation tests prepare an existing qdisc and then replace, change, delete, or show classes. The Scapy case sends packets to verify limit trimming. All cases expect exit code `0`.

## Dependencies

The tests require `tc`, `$DUMMY`, namespace setup, kernel `sch_fq_codel`, and Scapy for runtime queue testing. Output matching depends on stable serialization of limits, memory values, timing values, ECN state, and class information.

## Integration Points

This file bridges static qdisc configuration with active queue management behavior and class reporting. It also supports infra tests that use FQ-CoDel as a child under other classful schedulers.

## Risks

The combination of memory limits, packet limits, and timing units can be sensitive to parser/display changes. Packet-limit trimming depends on reliable traffic generation. Class output may vary with kernel or iproute2 changes.

## Test/Build Signals

Passing results show FQ-CoDel can be configured, mutated, displayed, and exercised under load. Failures point to missing `sch_fq_codel`, option parser regressions, output drift, Scapy issues, or queue trimming regressions.
