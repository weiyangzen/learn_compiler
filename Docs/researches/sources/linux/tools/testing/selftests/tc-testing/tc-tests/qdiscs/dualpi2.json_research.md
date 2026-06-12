# Research: sources/linux/tools/testing/selftests/tc-testing/tc-tests/qdiscs/dualpi2.json

## Purpose

This file contains 12 tests for the DualPI2 qdisc. It validates default creation and a set of accepted queue-management options, including memory limits, RTT bounds, ECN handling, overflow behavior, enqueue drop mode, GSO splitting control, and packet-based tuning parameters.

## Important APIs/Data Structures

The source is a tc-testing JSON array with standard fields, all category `qdisc/dualpi2` and requiring `nsPlugin`. Commands use `tc qdisc add ... dualpi2` on `$DUMMY` with options such as `memlimit`, `typical_rtt`, `max_rtt`, `any_ect`, `overflow`, `drop_enqueue`, `no_split_gso`, `step_thresh`, `min_qlen_step`, `coupling_factor`, and `classic_protection`.

## Control Flow

Each test adds a root DualPI2 qdisc with one option set, expects exit code `0`, verifies `tc qdisc show` output, and tears the qdisc down. There is no setup beyond the namespace-provided dummy device, so each case is independent.

## Dependencies

The tests require `tc`, `$DUMMY`, namespace setup, and kernel DualPI2 qdisc support. They depend on iproute2 recognizing and displaying DualPI2-specific option names and units.

## Integration Points

The file integrates the DualPI2 parser and kernel scheduler configuration path with the generic qdisc lifecycle used by tc-testing. It complements broader infra tests that use DualPI2 as a child under RED or SFB.

## Risks

DualPI2 may be unavailable on kernels without the relevant scheduler enabled. Since every case is a positive parser/configuration test, invalid input coverage is elsewhere or absent. Time and packet unit formatting changes can produce false output mismatches.

## Test/Build Signals

Passing results show the scheduler accepts the covered option set and serializes configuration through `tc qdisc show`. Failures point to missing `sch_dualpi2`, unsupported options, parser changes, or display formatting drift.
