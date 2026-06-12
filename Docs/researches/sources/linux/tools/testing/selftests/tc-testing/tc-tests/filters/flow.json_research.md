# Research: sources/linux/tools/testing/selftests/tc-testing/tc-tests/filters/flow.json

## Purpose

`flow.json` defines tc-testing coverage for the `flow` filter classifier. It validates flow key mapping, hash-key selection, arithmetic and bitwise operations on keys, baseclass and divisor handling, ematch and action attachment, listing, changing, replacing, and deleting flow filters.

## Important APIs and Data Structures

- Test objects use `id`, `name`, `category`, `plugins`, `setup`, `cmdUnderTest`, `expExitCode`, `verifyCmd`, `matchPattern`, `matchCount`, and `teardown`.
- The category is `filter/flow`; all cases require `nsPlugin`.
- The command API is `$TC filter add|change|replace|delete|show|get dev $DEV1 parent ffff: handle 1 prio 1 protocol ip flow ...`.
- Map keys include `dst`, `src`, `proto`, `proto-src`, `proto-dst`, `iif`, `priority`, `mark`, `nfct`, `nfct-dst`, `nfct-src`, `nfct-proto-src`, `nfct-proto-dst`, `rt-classid`, `sk-uid`, `sk-gid`, `vlan-tag`, and `rxhash`.
- Operations include `and`, `or`, `xor`, `rshift`, and `addend`; hash mode uses `hash keys`.
- One compound case combines `hash keys src`, `divisor 1024`, `baseclass 1:1`, a `cmp` ematch, and `action drop`.

## Control Flow

Each case configures ingress on `$DEV1`, runs a flow filter operation, verifies output, and deletes ingress. The add cases install filters with a single map key and operation, then verify normalized output such as zero-padded hex for bitwise masks or decimal display for `rshift`. Additional add cases cover many supported map keys using `addend 0xff`.

Hash cases validate `hash keys src` and a compound hash filter with divisor, baseclass, ematch, and action. The list case seeds multiple flow filters and verifies that `filter show` reports expected flow entries. Change and replace cases update an existing `rxhash` map key addend and verify the new value. The delete case removes a filter and verifies that the previously replaced value no longer appears.

## Dependencies

The file depends on `$TC`, `$DEV1`, namespace setup through `nsPlugin`, ingress qdisc support, and the `flow` classifier. The compound case also depends on ematch parsing for `cmp` and action support for `drop`.

## Integration Points

`flow.json` connects classifier key extraction with tc filter lifecycle operations. It verifies that the flow classifier can be attached under ingress, that classifier-specific key and operation options are preserved in dumps, and that shared filter verbs such as `show`, `change`, `replace`, and `delete` behave predictably for flow filters.

## Risks

All cases expect success, so the file will not detect whether invalid flow syntax is rejected. Regexes depend on normalized dump formatting for map keys, baseclass, chain, handle, and operation values. The delete case verifies absence of a value that was introduced by the earlier replacement setup, so setup sequencing must be correct. Some key names are similar, and one test name says `nfct-src` while the command and pattern use `nfct-dst`; report consumers should rely on command content for exact coverage.

## Test and Build Signals

Signals include successful loading of all 28 cases, expected exit code `0` for every command, clean ingress setup/teardown, exact `matchCount` values for `get` and `show`, correct normalized rendering of each map key and operation, and correct state transitions for change, replace, and delete.
