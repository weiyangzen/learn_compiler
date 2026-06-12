# Research: sources/linux/tools/testing/selftests/tc-testing/tc-tests/actions/gate.json

## Purpose
`gate.json` is a tc-testing catalog for the time-aware `gate` action. It validates priority, schedule entries, base time, cycle time, cycle time extension, replacement, deletion, listing, flushing, invalid index handling, and cookies.

## Important APIs/Data Structures
The file contains 12 JSON test objects with categories `actions` and `gate`. Commands use `tc action add/replace/delete/list/flush action gate` with options such as `priority`, `sched-entry`, `base-time`, `cycle-time`, `cycle-time-ext`, `index`, and `cookie`. Expected exits are `0` and `255`.

## Control Flow
Tests flush gate actions, add or replace gate definitions, verify with `tc action get/list action gate`, and flush after each case. Negative delete cases expect failure and zero matching state.

## Dependencies
The catalog depends on iproute2 support for `act_gate`, kernel gate action support, time/schedule option parsing, and stable tc output formatting for nanosecond values and schedule entries.

## Integration Points
It is part of the tdc action test suite and covers gate-specific parser/kernel behavior distinct from qdisc-level taprio helpers.

## Risks
Gate action availability is kernel-version and configuration dependent. Time formatting in tc output can change and break regexes. Schedule semantics are only lightly validated through output matching, not packet timing.

## Test/Build Signals
Pass confirms gate actions can be configured and reported with expected schedule options. Failure often indicates missing `act_gate`, tc syntax drift, or output mismatch.
