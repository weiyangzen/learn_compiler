# Research: sources/linux/tools/testing/selftests/tc-testing/tc-tests/actions/sample.json

## Purpose

This file defines 29 tc-testing cases for the `sample` traffic-control action. It validates mandatory sampling arguments, control actions, truncation size, boundary values for rate/group/trunc/index, cookies, replacement behavior, deletion behavior, and invalid `goto chain` replacement preservation.

## Important APIs/Data Structures

The file is a JSON array of tc-testing cases. The tested CLI API is:

- `tc actions add action sample rate <n> group <n> [trunc <n>] [control] [index n] [cookie hex]`
- `tc actions replace action sample ...`
- `tc actions del action sample index <n>`
- `tc actions get/list action sample`

The action state fields checked by regexes are sampling rate rendered as `rate 1/<n>`, psample group, optional `trunc_size`, control action, index, reference count, and cookie.

## Control Flow

Each case flushes sample actions, runs a command, and verifies state with `get` or `list`. The first group covers valid mandatory `rate` and `group` plus controls `continue`, `drop`, `reclassify`, `pipe`, and `jump`.

Invalid-add tests check rate zero, unknown control word, missing both mandatory arguments, missing rate, and missing group. Boundary tests accept maximum unsigned 32-bit values for rate, group, truncation size, and index, and reject values above that range. Cookie and replacement tests confirm that existing actions can be updated for rate, group, truncation, and control. Delete tests verify successful removal of an existing indexed action and failure when deleting a missing index.

## Dependencies

All cases require `nsPlugin` and `$TC`. The kernel and iproute2 build must support the `sample` action and psample group reporting. No device or filter setup appears in this file; all tests manage standalone action state.

## Integration Points

The categories are `actions` and `sample`. The suite integrates tc-testing with the sample action parser and the kernel action dump path. It also verifies that mandatory parser arguments map to the action object and that replacement reuses the same action index.

Sampling actions typically feed psample users, but this file only tests configuration state, not packet delivery to psample listeners.

## Risks

The suite is sensitive to output spelling such as `rate 1/<n>`, `trunc_size`, and placement of `pipe` before `index`. If tc output changes while semantics remain correct, patterns may need adjustment.

There are two tests with the same name and command for missing group, with different IDs. That may be intentional duplicate coverage, but it increases maintenance noise if the grammar changes.

The invalid `goto chain` replacement case expects command failure and verifies that a preexisting action at index 90 remains as `pass` with its original rate/group. This is a state-preservation check, not merely parser rejection.

## Test/Build Signals

The file contains 17 success-path tests and 12 expected-failure tests. Passing signals include required argument enforcement, unsigned 32-bit boundary handling, cookie output, successful replacement of each mutable field, and correct delete behavior for existing versus missing actions.
