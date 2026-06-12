# Research: sources/linux/tools/testing/selftests/tc-testing/tc-tests/actions/skbmod.json

## Purpose

This file defines 18 tc-testing cases for the `skbmod` traffic-control action. It validates packet header modification commands for destination MAC, source MAC, EtherType, MAC swapping, ECN marking, control actions, cookies, listing, single-action lookup, deletion, flushing, and invalid replacement behavior.

## Important APIs/Data Structures

The file is a JSON array of tc-testing case objects. The tested CLI API includes:

- `tc actions add action skbmod set dmac <mac>`
- `tc actions add action skbmod set smac <mac>`
- `tc actions add action skbmod set etype <ethertype>`
- `tc actions add action skbmod swap mac`
- `tc actions add action skbmod ecn`
- controls `pipe`, `reclassify`, `drop`, `continue`, and `pass`
- `index`, `cookie`, `get`, `ls`, `del`, and `flush`

The important output state includes control action, operation type, normalized MAC address, normalized EtherType, index, reference count, and cookie.

## Control Flow

Each case flushes `skbmod` state in setup, runs the command under test, and verifies with `ls` or `get`. Positive tests add destination and source MAC rewrites, set EtherType, swap MAC addresses, apply each supported control, attach a cookie, list five configured actions, retrieve a specific action from a list, delete an indexed action, flush all actions, and add ECN marking.

Negative tests reject malformed MAC addresses, EtherType overflow, and invalid `goto chain` replacement. The invalid replacement test verifies that an existing indexed action remains `pass set etype 0x1111` after the failed replacement.

## Dependencies

All cases require `nsPlugin` and `$TC`. No device or packet-flow setup is present; the suite tests standalone action configuration state.

The environment must support skbmod action features for MAC rewrite, EtherType rewrite, MAC swap, and ECN marking. The expected output normalizes uppercase input MAC bytes to lowercase and EtherType output to uppercase hex in some cases.

## Integration Points

The categories are `actions` and `skbmod`. The file integrates tc-testing with the skbmod parser and action dump path. It also covers generic action operations: list, get by index, delete, flush, and replacement failure preservation.

The ECN case extends coverage beyond MAC/EtherType rewrite into skbmod's ECN operation while using the same management and verification flow.

## Risks

Output normalization is a major risk. The tests expect source MAC `77:88:99:AA:BB:CC` to print lowercase and EtherType values such as `0xfefe` to print as `0xFEFE`. Formatting or casing changes can fail tests without semantic regression.

The invalid EtherType and MAC tests rely on parser rejection before state creation. The invalid replacement test depends on setup preserving an existing action at index 90 and on failed replacement leaving it unchanged.

Because no traffic is sent, the tests validate configuration and dump state, not actual packet mutation behavior.

## Test/Build Signals

The file contains 15 success-path tests and 3 expected-failure tests. Passing signals include accepted MAC/EtherType/swap/ECN operations, correct control output, cookie persistence, list/get/delete/flush behavior, parser rejection of invalid inputs, and state preservation after failed replacement.
