# Research: sources/linux/tools/testing/selftests/tc-testing/tc-tests/actions/simple.json

## Purpose

This file defines 9 tc-testing cases for the `simple` traffic-control action. It validates storing and reporting simple string data, changing an existing action, duplicate-index rejection, listing, deletion, flushing, invalid replacement control behavior, and cleanup behavior after failed action batches.

## Important APIs/Data Structures

The file is a JSON array of tc-testing case objects. The tested CLI surface is:

- `tc actions add action simple sdata "<text>" index <n>`
- `tc actions change action simple sdata "<text>" index <n>`
- `tc actions replace action simple ...`
- `tc actions delete action simple index <n>`
- `tc actions list/flush action simple`

The primary action state is the string payload printed as `Simple <...>`, the action index, and reference information. Some tests also depend on batch behavior encoded in setup commands, even though the final command under test is a normal add.

## Control Flow

Each test uses setup to flush or create simple actions, runs one command, then verifies with `tc actions list`. Positive tests add data, change data at an index, list three created actions, delete one action, flush all actions, and validate that later simple additions succeed after failed batch attempts.

Negative tests reject duplicate action indexes and invalid `goto chain` control replacement. The invalid replacement case checks that an existing action at index 90 still contains `hello`, proving that failed replacement did not mutate the existing action.

## Dependencies

All cases require `nsPlugin` and `$TC`. No device or traffic setup appears in this file; it exercises standalone action management.

The test runner must execute setup and teardown in order because several tests depend on pre-created indexes or on cleanup after intentionally failed batches.

## Integration Points

The categories are `actions` and `simple`. This suite connects tc-testing to the simple action parser and output path. It is also a compact regression set for generic action behavior such as duplicate-index rejection, delete, flush, and change semantics.

The two cleanup tests integrate with batch error handling: they verify that a failed multi-action operation does not leave partial state that prevents later valid additions.

## Risks

The verification regexes depend on exact `Simple <text>` output. String escaping and shell quoting around `sdata` are important because the payload may contain spaces.

The cleanup tests are subtle because their names refer to failed batch operations that are established in setup rather than visible in the `cmdUnderTest` summary alone. Changing setup handling in the harness could alter their meaning.

## Test/Build Signals

The file contains 7 success-path tests and 2 expected-failure tests. Passing signals include visible string updates, duplicate-index failure with no unintended replacement, successful list/delete/flush state transitions, and clean state after failed batch add/change scenarios.
