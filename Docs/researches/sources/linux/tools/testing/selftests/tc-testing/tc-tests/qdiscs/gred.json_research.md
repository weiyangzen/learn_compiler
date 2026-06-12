# Research: sources/linux/tools/testing/selftests/tc-testing/tc-tests/qdiscs/gred.json

## Purpose

This file defines 7 tests for the Generic Random Early Detection qdisc, `gred`. It validates setup of virtual queues, default queue selection, `grio`, limit configuration, ECN, harddrop, change-time RED parameters, and class display.

## Important APIs/Data Structures

The source is a tc-testing JSON array, category `qdisc/gred`, with `nsPlugin` required for all cases. Commands use `tc qdisc add|change ... gred` and `tc class show`. Options include `setup vqs`, `default`, `grio`, `limit`, `ecn`, `harddrop`, `min`, `max`, `burst`, `avpkt`, `bandwidth`, `DP`, and `probability`.

## Control Flow

Most cases create GRED as root on `$DUMMY`, verify output, and delete it. The change test first creates a GRED setup, then applies RED parameters for one drop precedence. The class-show test creates the qdisc and verifies class output. All expected exits are `0`.

## Dependencies

The tests require `tc`, `$DUMMY`, namespace setup, and kernel `sch_gred`. Verification depends on stable rendering for virtual queue setup, default queue, RED parameters, and class data.

## Integration Points

This file integrates GRED's two-phase setup/configuration model with tc-testing. It also touches class display and RED-style parameter parsing used by related qdiscs.

## Risks

GRED has stateful setup requirements, so tests may fail if change commands run without the expected virtual queue state. Numeric unit output for limits and bandwidth can drift. ECN and harddrop display differences may cause benign verification failures.

## Test/Build Signals

Passing results confirm GRED can create virtual queues, alter RED parameters, and expose class data. Failures point to missing `sch_gred`, parser changes, setup-state bugs, or output format drift.
