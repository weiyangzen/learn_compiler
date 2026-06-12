# Research: sources/linux/tools/testing/selftests/tc-testing/tc-tests/qdiscs/drr.json

## Purpose

`drr.json` validates basic Deficit Round Robin qdisc behavior. Its four cases cover root creation, deletion, class display, and rejection of an invalid root-class identifier.

## Important APIs/Data Structures

The file uses `tc qdisc add|del|show` and `tc class add|show` with `drr`. The invalid case attempts `classid ffff:ffff` under `parent ffff:`, representing `TC_H_ROOT`, and expects rejection.

## Control Flow

The create case installs a root DRR qdisc on `$DUMMY` and verifies it appears. The delete case preinstalls DRR, deletes it by handle, and verifies show output no longer matches the old qdisc. The class case verifies `class drr 1:` output. The negative class case runs the invalid class add and expects exit `2`.

## Dependencies

The tests require `nsPlugin`, `$TC`, `$DUMMY`, and DRR qdisc/class support. They rely on tc class output for DRR and on kernel validation rejecting `TC_H_ROOT` as a user-created class.

## Integration Points

This file links qdisc lifecycle operations with class operations for a classful scheduler. It also checks the boundary between valid class IDs and reserved root identifiers.

## Risks

Coverage is intentionally narrow; it confirms DRR availability and core class validation but not scheduling behavior. The delete verification depends on clean qdisc state after teardown. Missing DRR support causes broad failure.

## Test/Build Signals

Signals include valid JSON, four collected DRR tests, three expected successes and one expected exit `2`, visible `qdisc drr` and `class drr` output, and correct rejection of the root class ID.
