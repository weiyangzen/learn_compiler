# Research: sources/linux/tools/testing/selftests/tc-testing/tc-tests/actions/nat.json

## Purpose

This file defines 27 tc-testing cases for the `nat` traffic-control action. The suite checks ingress and egress NAT action creation, control actions, wildcard source selectors, cookies, index boundaries, replacement failure behavior, and delete behavior.

## Important APIs/Data Structures

The file is a JSON array of tc-testing case objects with command, expected exit code, verification, and cleanup fields. The tested user API is:

- `tc actions add action nat <ingress|egress> <old-address> <new-address> [control] [index n] [cookie hex]`
- `tc actions replace action nat ...`
- `tc actions del action nat index <n>`
- `tc actions get/list/ls action nat`

The action's important data fields are NAT direction, source match prefix, translated address, control action, index, reference count, and cookie. The tests show that `default`, `any`, and `all` normalize to `0.0.0.0/0`, while literal IPv4 addresses normalize to `/32`.

## Control Flow

Most cases begin with `$TC actions flush action nat`, run one add/replace/delete command, and verify with `get` or `ls`. Ingress tests validate default `pass`, explicit `pipe`, `continue`, `reclassify`, `jump`, `drop`, max index `4294967295`, invalid index overflow, invalid IPv4 syntax, invalid extra argument, wildcard source aliases, and cookie support.

Egress tests mirror the control-action coverage and wildcard aliases, then add cookie coverage. Delete tests first create an indexed action in setup, then verify successful deletion or expected failure when deleting a nonexistent index. The invalid `goto chain` replacement test expects command failure while verifying that an existing action at index 90 remains unchanged.

## Dependencies

All cases require `nsPlugin` and the `$TC` harness variable. They require kernel and iproute2 support for the legacy `nat` action. No explicit interface setup appears in this file; the tests operate on standalone action state.

The suite relies on the tc-testing runner honoring setup arrays that permit flush to fail when no state exists.

## Integration Points

The categories are `actions` and `nat`, making the file part of the action parser/state test set. The file integrates with tc through action object management rather than qdisc or filter attachment.

The output checks bind parser inputs to kernel-visible state: address aliases must normalize consistently, controls must print as expected, and cookies must survive a round trip through `tc actions get`.

## Risks

The regexes depend on exact tc output spacing, including the two spaces before `nat` in several patterns. They also depend on address normalization to `/32` or `0.0.0.0/0`, and on controls printing in the same order relative to `index` and `cookie`.

The invalid replacement case is a state-preservation check: if parser failure partially mutates existing action state, the test should catch it. That also means setup state is critical for interpreting the failure correctly.

Because `nat` is a specialized action, environments without kernel support or with changed iproute2 formatting may fail the suite before the tested semantics are reached.

## Test/Build Signals

The file contains 22 success-path tests and 5 expected-failure tests. Passing signals include correct action creation for ingress/egress, wildcard alias normalization, cookie persistence, max index acceptance, invalid input rejection with exit code `255`, and correct delete semantics for existing and missing indexes.
