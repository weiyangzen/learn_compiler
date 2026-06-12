# Research: sources/linux/tools/testing/selftests/tc-testing/tc-tests/qdiscs/fq_pie.json

## Purpose

This file contains 2 tests for FQ-PIE. One verifies behavior for a high `flows` value during creation, and the other checks packet-driven qdisc limit trimming after changing the limit.

## Important APIs/Data Structures

The JSON array uses the tc-testing schema and category `qdisc/fq_pie`. One case requires `nsPlugin`; the trimming case requires both `nsPlugin` and `scapyPlugin`. Commands use `tc qdisc add ... fq_pie flows 65536` and `tc qdisc change ... fq_pie limit 1`.

## Control Flow

The first test adds FQ-PIE on `$DUMMY`, expects success, verifies output, and removes it. The second sets up FQ-PIE on `$DEV1`, changes the limit to one packet, sends or observes traffic via the Scapy-backed harness, and verifies trimming behavior. Both expect exit code `0`.

## Dependencies

The tests require `tc`, namespace devices, kernel `sch_fq_pie`, and Scapy for the trimming case. They depend on FQ-PIE option display and queue statistic behavior.

## Integration Points

The file gives targeted coverage for FQ-PIE parser and runtime limit enforcement. It complements broader infrastructure tests that use FQ-PIE as a child qdisc under TBF.

## Risks

The file is intentionally small, so it is not comprehensive option coverage. The `flows 65536` case is sensitive to allowed range changes. The runtime trimming case depends on packet injection and queue observation, making environment setup important.

## Test/Build Signals

Passing results show FQ-PIE accepts the tested flow count and enforces limit trimming under traffic. Failures indicate missing `sch_fq_pie`, changed flow limits, Scapy problems, or runtime queue behavior regressions.
