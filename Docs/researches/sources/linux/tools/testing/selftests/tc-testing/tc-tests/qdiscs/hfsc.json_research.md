# Research: sources/linux/tools/testing/selftests/tc-testing/tc-tests/qdiscs/hfsc.json

## Purpose

This file provides 8 tests for the Hierarchical Fair Service Curve qdisc, `hfsc`. It validates root qdisc creation, service curve class creation with `sc`, `ul`, `rt`, and `ls` parameters, deletion, class display, and a regression where an inner realtime class is upgraded to service curve behavior.

## Important APIs/Data Structures

The JSON array follows the tc-testing schema. All cases are category `qdisc/hfsc` and require `nsPlugin`. Commands exercise `tc qdisc add|del ... hfsc`, `tc class add|show ... hfsc`, and service curve parameters including `rate`, `umax`, and `dmax`.

## Control Flow

The creation test adds HFSC as root. Class tests prepare a root HFSC qdisc and add classes with specific service curve forms. Delete and class-show cases seed state before executing the command under test. The inner-class upgrade case builds a nested class hierarchy and verifies the resulting class configuration. All tests expect exit code `0`.

## Dependencies

The suite requires `tc`, `$DUMMY`, namespace setup, and kernel `sch_hfsc`. Verification depends on stable class and service curve output.

## Integration Points

These tests integrate classful scheduler setup with service curve parser behavior. HFSC also appears in infrastructure tests with nested child qdiscs, so this file provides focused baseline coverage for its own class operations.

## Risks

Service curve syntax has several related forms, making parser regressions easy to introduce. Class hierarchy behavior is sensitive to parent identifiers. Output formatting for rates and time values may vary.

## Test/Build Signals

Passing results indicate HFSC qdisc and class creation work for the covered curve forms, deletion works, class data is visible, and the inner-class upgrade path is stable. Failures suggest missing `sch_hfsc`, parser drift, hierarchy handling bugs, or display changes.
