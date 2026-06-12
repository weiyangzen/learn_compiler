# Research: sources/linux/tools/testing/selftests/tc-testing/tc-tests/qdiscs/codel.json

## Purpose

`codel.json` validates the CoDel qdisc parser and lifecycle. Its ten cases cover default creation, `limit`, `target`, `interval`, `ecn`, `ce_threshold`, delete, replace, change, and limit trimming.

## Important APIs/Data Structures

The tested API is `tc qdisc add|replace|change|del|show` with root `codel`. Parameters include packet `limit`, time values for `target` and `interval`, ECN enablement, and `ce_threshold`. The limit trimming case uses `$DEV1` and checks stats after reducing the queue limit.

## Control Flow

Creation cases add CoDel on `$DUMMY` and match normalized output such as `limit 1000p target 5ms interval 100ms`. Mutation cases install a baseline qdisc and then replace or change a parameter before verifying output. The trimming case changes an existing qdisc on `$DEV1` to `limit 1` and verifies the new limit is reported.

## Dependencies

The cases require `nsPlugin`, `$TC`, `$DUMMY`, `$DEV1`, and kernel/iproute2 CoDel support. Regexes depend on tc time normalization, including microsecond input being displayed as milliseconds or seconds where appropriate.

## Integration Points

The file integrates CoDel option parsing with qdisc replacement/change/delete handling and queue limit enforcement. The trimming case reaches beyond parser output into queue state update behavior.

## Risks

Time formatting and default values are the main compatibility risks. The limit trimming case depends on preexisting qdisc state on `$DEV1` from setup and can be sensitive to traffic/state isolation. All cases expect exit `0`.

## Test/Build Signals

Signals include valid JSON, ten collected CoDel tests, all expecting exit `0`, correct `limit`, `target`, `interval`, `ecn`, and `ce_threshold` output, and successful limit reduction to `1p`.
