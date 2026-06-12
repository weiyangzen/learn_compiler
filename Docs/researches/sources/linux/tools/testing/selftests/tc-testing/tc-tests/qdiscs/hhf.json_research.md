# Research: sources/linux/tools/testing/selftests/tc-testing/tc-tests/qdiscs/hhf.json

## Purpose

This file contains 10 tests for the Heavy-Hitter Filter qdisc, `hhf`. It validates default creation, limit and quantum settings, heavy-hitter timing and byte thresholds, non-heavy-hitter weighting, change behavior, class display, and packet-driven limit trimming.

## Important APIs/Data Structures

The JSON array uses standard tc-testing fields. All entries are category `qdisc/hhf`; most require `nsPlugin`, and the trimming case also requires `scapyPlugin`. Commands use `tc qdisc add|change ... hhf` and `tc class show`, with options `limit`, `quantum`, `reset_timeout`, `admit_bytes`, `evict_timeout`, and `non_hh_weight`.

## Control Flow

Creation tests install HHF on `$DUMMY`, verify the configured option, and tear it down. The change and class-show tests seed an HHF qdisc before running the command under test. The Scapy-backed trimming case drives packets through the qdisc to verify queue limit behavior. All cases expect exit code `0`.

## Dependencies

The tests require `tc`, `$DUMMY`, namespace setup, kernel `sch_hhf`, and Scapy for runtime trimming. Verification depends on stable option names, time-unit formatting, and class/statistic output.

## Integration Points

The file validates HHF's configuration path and runtime queue enforcement. It also supports broader qdisc infrastructure coverage where HHF is nested under TBF or used in child-qdisc validation.

## Risks

HHF is less commonly enabled than core qdiscs, so missing kernel support is a practical risk. Timing values such as `100ms` and `0.5s` may serialize differently. Runtime trimming depends on packet generation and queue observation.

## Test/Build Signals

Passing results show HHF can be configured, changed, displayed, and exercised under packet load. Failures indicate missing `sch_hhf`, parser or display drift, Scapy setup issues, or queue limit behavior regressions.
