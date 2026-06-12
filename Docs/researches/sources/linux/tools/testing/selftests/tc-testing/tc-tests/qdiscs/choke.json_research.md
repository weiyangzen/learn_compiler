# Research: sources/linux/tools/testing/selftests/tc-testing/tc-tests/qdiscs/choke.json

## Purpose

`choke.json` validates CHOKE qdisc creation and lifecycle behavior. Its eight cases cover default parameters, `min`, `max`, `ecn`, `burst`, delete, replace, and change operations.

## Important APIs/Data Structures

The file uses tc-testing case records around `tc qdisc add|replace|change|del|show` with root `choke`. Command parameters include `limit`, `bandwidth`, `min`, `max`, `ecn`, and `burst`; verification focuses on printed packet limits and ECN state.

## Control Flow

Each creation case adds CHOKE on `$DUMMY` and checks `tc qdisc show` for normalized `limit`, `min`, and `max` values. Delete, replace, and change cases start from configured CHOKE state, perform the requested lifecycle command, and verify the expected resulting or absent qdisc state through show output.

## Dependencies

The tests require `nsPlugin`, `$TC`, `$DUMMY`, and CHOKE qdisc support. They depend on tc calculating and printing default `min` and `max` thresholds from `limit` and `bandwidth`.

## Integration Points

This file exercises CHOKE option parsing, qdisc replacement/change paths, and root handle deletion. It is a focused per-qdisc complement to the broader qdisc infrastructure accounting tests.

## Risks

Derived defaults such as `min 83p` and `max 250p` are sensitive to kernel/iproute2 calculation changes. The `burst` option is accepted but not explicitly surfaced in the matched output, so that case mainly tests parser acceptance.

## Test/Build Signals

Signals include valid JSON, eight collected CHOKE tests, all expecting exit `0`, stable threshold output in `tc qdisc show`, accepted ECN and burst options, and clean lifecycle operations.
