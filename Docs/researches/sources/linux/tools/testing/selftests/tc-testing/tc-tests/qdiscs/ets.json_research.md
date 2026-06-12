# Research: sources/linux/tools/testing/selftests/tc-testing/tc-tests/qdiscs/ets.json

## Purpose

This file provides 49 tests for the Enhanced Transmission Selection qdisc, `ets`. It covers accepted and rejected combinations of `bands`, `quanta`, `strict`, and `priomap`, class display for band classes, default priority mapping behavior, band/class mutation, and an offload overflow regression where quanta sums wrap a 32-bit value.

## Important APIs/Data Structures

The source is a tc-testing JSON array with standard case fields, all category `qdisc/ets` and requiring `nsPlugin`. Commands use `tc qdisc add|change|show ... ets` and `tc class show|change ... ets`. Expected exits include `0` for valid configurations, `1` or `2` for rejected argument combinations, and one `255` case for an error path.

## Control Flow

Early tests create ETS with different legal combinations and verify resulting qdisc output. Middle tests inspect classes such as `:1`, `:2`, `:3`, and strict classes. Negative tests try too many or too few bands, excess priomap entries, priorities outside configured band ranges, zero or missing quanta, and missing parameters. Later tests change band quantum or strict-band class state and exercise overflow behavior. Teardown removes the root qdisc when creation succeeded.

## Dependencies

The suite requires `tc`, `$DUMMY`, namespace isolation, and kernel `sch_ets`. Verification depends heavily on stable output for ETS bands, strict counts, quanta, priomap expansion, class identifiers, and error messages.

## Integration Points

These cases integrate parser validation, scheduler state creation, class reporting, and class mutation for a classful qdisc. The overflow case connects software configuration to offload-related arithmetic safety.

## Risks

This is one of the densest qdisc JSON files in the group, with many boundary cases. The primary risks are off-by-one mistakes in band limits, mismatched quanta/strict counts, incorrect default priomap behavior, and integer overflow in offload calculations. Textual verification is likely to break if iproute2 changes how it prints priomap or class data.

## Test/Build Signals

Passing results show ETS accepts valid configurations, rejects invalid cardinalities and mappings, exposes classes correctly, and handles class changes safely. Failures can identify missing `sch_ets`, parser regressions, class mutation bugs, default mapping changes, or overflow handling defects.
