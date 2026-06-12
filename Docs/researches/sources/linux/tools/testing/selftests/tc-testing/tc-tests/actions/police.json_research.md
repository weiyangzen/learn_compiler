# Research: sources/linux/tools/testing/selftests/tc-testing/tc-tests/actions/police.json

## Purpose

This file defines 34 tc-testing cases for the `police` traffic-control action. It validates bandwidth and packet-rate policing syntax, burst and MTU handling, peakrate requirements, overhead and link-layer options, conform/exceed controls, cookies, indexing, list/get/delete/flush behavior, skip-hardware flags, and invalid value rejection.

## Important APIs/Data Structures

The file is a JSON array of tc-testing test cases. The tested CLI surface includes:

- `tc actions add action police rate <rate> burst <size> [mtu size] [peakrate rate]`
- `tc actions add action police pkts_rate <n> pkts_burst <n>`
- `overhead <bytes>` and `linklayer <ethernet|atm>`
- `conform-exceed <control>/<control>` including symbolic and numeric controls
- direct controls such as `continue`, `drop`, `ok`, `reclassify`, and `pipe`
- `index`, `cookie`, `skip_hw`, `get`, `list`, `delete`, and `flush`

Important state fields are the hexadecimal action index printed as `police 0x...`, rate, burst, MTU, peakrate, packet-rate parameters, action/control pair, overhead, linklayer, cookie, and hardware skip flag.

## Control Flow

Most tests flush police state, run one command, and verify printed action state. Positive tests cover valid rate/burst combinations, MTU, peakrate with MTU, overhead, Ethernet and ATM link-layer output, conform/exceed pairs, cookies, maximum index, single-action retrieval, listing multiple actions, flushing, direct controls, packet-per-second policing, and `skip_hw`.

Negative tests verify duplicate index failure, peakrate without MTU, invalid rate/burst/peakrate/MTU units, invalid conform/exceed numeric values, unsupported `goto chain` controls, and mutual exclusion between byte-rate and packet-rate policing. Deletion and list/get tests use setup sections to create prerequisite actions before the command under test.

## Dependencies

All cases require `nsPlugin` and the `$TC` variable. The kernel and iproute2 build must support the `police` action, byte-rate tables, packet-rate policing, and hardware offload flags.

The expected output allows one burst-size spelling in some cases, such as `(1024Kb|1Mb)`, which accounts for known formatting variation while still checking semantic state.

## Integration Points

The categories are `actions` and `police`. This suite integrates the tc-testing runner with the police action parser and the dumped action representation. It also covers shared action-management behavior through indexes, duplicate-index rejection, listing multiple independent actions, deletion, and flush.

The packet-rate cases integrate newer `pkts_rate`/`pkts_burst` parser paths with the same action dump interface used for byte-rate policing.

## Risks

Rate and size units are output-normalized by tc, so changes in unit formatting can cause false failures. The suite expects values such as `1Kbit`, `10Kb`, `2Kb`, `4Gb` or `4096Mb`, and hex indexes like `0xffffffff`.

Peakrate validation is coupled to MTU handling: the test expects peakrate without MTU to fail. If parser defaults change, this behavior must be reviewed carefully. The invalid `goto chain` replacement test assumes failed replacement leaves an existing action unchanged.

Hardware flag output for `skip_hw` is checked with a grep, so formatting around that token is less constrained than other tests but still requires the token to be present.

## Test/Build Signals

The file contains 23 success-path tests and 11 expected-failure tests. Passing signals include correct rate and packet-rate output, expected control actions, index formatting, cookie persistence, delete/flush state removal, duplicate and invalid unit rejection, and successful display of `skip_hw`.
