# Research: sources/linux/tools/testing/selftests/tc-testing/tc-tests/infra/filter.json

## Purpose

`filter.json` contains three infrastructure regression tests for filter lifecycle and shared-block validation. It focuses on failure behavior rather than successful filter creation.

## Important APIs/Data Structures

The file uses standard tc-testing case objects. The tested command forms are `tc filter add dev $DUMMY chain 0 parent 1:`, `tc filter add block 1 protocol ip prio 1 fw`, and `tc filter add block 1 protocol ip prio 1 handle 1 flow map key dst`. The expected results are all exit `2` failures.

## Control Flow

The chain test sets up a qdisc/filter condition, deletes a priority-zero chain filter path, and asserts the operation does not trigger the historical soft-lockup behavior. The shared-block tests attempt incomplete `fw` and `flow` filter creation on block `1`; both are expected to be rejected during configuration and then cleaned up.

## Dependencies

These tests require `nsPlugin`, `$TC`, `$DUMMY`, block filter support, and the `fw` and `flow` classifiers. They depend on kernel validation returning failure for empty or incomplete shared-block filter configuration.

## Integration Points

The cases sit at the boundary between classifier parsing, shared filter block setup, chain handling, and qdisc parent validation. They are regression-style infrastructure tests rather than classifier feature tests.

## Risks

Because every command is expected to fail, a false positive can occur if setup fails before the intended command path is reached. The soft-lockup regression relies on runtime behavior that is not fully expressed by a simple regex. Shared-block rejection messages may vary, but the file primarily keys on exit status.

## Test/Build Signals

Signals include valid JSON, three collected infrastructure/filter tests, all expecting exit `2`, no soft-lockup during the chain case, and no leaked shared block or qdisc state after teardown.
