# Research: sources/linux/tools/testing/selftests/tc-testing/tc-tests/actions/skbedit.json

## Purpose

This file defines 30 tc-testing cases for the `skbedit` traffic-control action. It validates editing skb metadata fields such as mark, mark mask, priority, queue mapping, packet type, inherited DS field behavior in batches, control actions, cookies, index limits, replacement, deletion, flushing, and batch add/delete behavior.

## Important APIs/Data Structures

The file is a JSON array of tc-testing case objects. The tested CLI API includes:

- `tc actions add action skbedit mark <value>[/mask]`
- `skbedit prio|priority <value>`
- `skbedit queue_mapping <value>`
- `skbedit ptype <host|otherhost>`
- `skbedit ... inheritdsfield`
- controls `pipe`, `reclassify`, `pass`, `drop`, `jump <n>`, and `continue`
- `index`, `cookie`, `replace`, `del`, `list`, `get`, and `flush`

The important action state fields are mark and optional mask, priority, queue mapping, packet type, control action, index, reference count, cookie, and batch-created action counts.

## Control Flow

Most tests flush existing `skbedit` state, run one add/replace/delete command, and verify with `list` or `get`. Positive tests cover valid marks, maximum 32-bit mark and mask values, replacing a mask, priority, queue mapping, valid packet types, all supported controls, cookies, maximum 32-bit index, listing, deletion, flushing, and batches of 32 actions.

Negative tests reject mark overflow, mask overflow, malformed negative mask, invalid priority string, queue mapping above 16-bit range, invalid packet type, index overflow, and invalid `goto chain` replacement. The invalid replacement case verifies that an existing action remains `ptype host pass` at index 90 after the failed command.

Batch tests construct 32 repeated actions with queue mapping, priority, mark/mask, ptype, `inheritdsfield`, index, and cookie, then delete the same indexes in one command.

## Dependencies

All cases require `nsPlugin` and `$TC`. No explicit qdisc or interface setup appears in the file; it tests standalone action object management.

The queue-mapping checks depend on the parser enforcing a 16-bit limit. Mark, mask, and index checks depend on unsigned 32-bit validation.

## Integration Points

The categories are `actions` and `skbedit`. The suite integrates tc-testing with skbedit's parser, kernel action state, and action dump output. It also exercises generic action management through replacement, delete, flush, list, get, and batch command parsing.

The batch cases are integration points for command-line batching and multi-action cleanup because they require exactly 32 visible action indexes after add and none after delete.

## Risks

The regexes are sensitive to spacing in skbedit output, including double spaces before some fields and the spelling `priority :<n>`. Formatting-only changes can cause failures.

`inheritdsfield` is included in the batch command but not explicitly asserted in the match pattern, so that part of the batch command mainly tests parser acceptance rather than output content. Queue mapping range behavior may vary if kernel or iproute2 validation rules change.

The invalid replacement test checks state preservation after parser failure and depends on setup creating the original action correctly.

## Test/Build Signals

The file contains 22 success-path tests and 8 expected-failure tests. Passing signals include correct mark/mask and metadata output, accepted boundary values, rejected overflows and malformed inputs, cookie persistence, exact list counts, delete/flush cleanup, and 32-action batch add/delete counts.
