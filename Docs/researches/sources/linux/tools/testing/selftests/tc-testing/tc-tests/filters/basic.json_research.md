# Research: sources/linux/tools/testing/selftests/tc-testing/tc-tests/filters/basic.json

## Purpose

`basic.json` defines tc-testing coverage for the `basic` filter classifier. It focuses on ematch parsing and display for `cmp`, `u32`, and `canid` expressions, plus basic filter listing with handles, priorities, protocols, class IDs, and actions.

## Important APIs and Data Structures

- Test objects use the common tc-testing fields `id`, `name`, `category`, `plugins`, `setup`, `cmdUnderTest`, `expExitCode`, `verifyCmd`, `matchPattern`, `matchCount`, and `teardown`.
- The shared category is `filter/basic`; all cases require `nsPlugin`.
- The core command API is `$TC filter add|show|get dev $DEV1 parent ffff: ... basic ...`.
- Fixtures consistently add an ingress qdisc with `$TC qdisc add dev $DEV1 ingress` and remove it with `$TC qdisc del dev $DEV1 ingress`.
- Match expressions include `cmp(...)`, logical `not`, `and`, `or`, `u32(...)`, and `canid(...)`.
- Actions and outcomes include `classid 1:1`, `action pass`, `action gact drop`, and multi-action sequences such as `skbedit mark 7 pipe action gact drop`.

## Control Flow

Each case creates ingress state on `$DEV1`, runs a `filter add` or `filter show` command, verifies the resulting filter dump, and removes the ingress qdisc. The first group covers `cmp` ematches at link, network, and transport layers with `u8`, `u16`, and `u32` widths, optional `trans`, masks, comparison operators, default class IDs, and single or multiple actions. Logical-expression cases combine comparisons with `not`, `and`, and `or`.

The `u32` group checks valid byte, halfword, and word expressions at zero, positive, negative, and `nexthdr+` offsets. It also intentionally submits malformed expressions with oversized values or masks, missing `at`/offset/value components, and nonnumeric tokens, expecting exit code `1` and no matching filter. The `canid` group validates standard frame format and extended frame format forms, optional masks, repeated entries, and mixed SFF/EFF expressions. The final cases add multiple filters and list basic filters with broader dump matching.

## Dependencies

The file depends on the tc-testing namespace plugin, `$TC`, `$DEV1`, ingress qdisc support, and tc parser support for the `basic` classifier and ematch modules used by `cmp`, `u32`, and `canid`. It also depends on action modules referenced in commands, including `gact` and `skbedit`, for cases that attach explicit actions.

## Integration Points

`basic.json` exercises the classifier path under the ingress qdisc and validates interaction between classifier handles, protocol and priority selection, ematch parsing, class ID assignment, and action binding. It integrates tc filter lifecycle commands with ematch-specific textual output, making it a useful signal for parser and dump regressions across the basic classifier and shared ematch code.

## Risks

The file has many regexes that encode tc's normalized ematch display, including numeric layer names such as `layer 0`, escaped parentheses, and canonical mask formatting. Negative `u32` cases rely on parser rejection returning exit code `1`; changes in error classification can alter expected status without changing kernel behavior. Because every case creates and deletes the ingress qdisc, teardown failure or leaked filters can contaminate subsequent cases. Multi-action cases depend on action dump ordering.

## Test and Build Signals

Signals include successful parsing of all 60 cases, expected exit codes `0` or `1`, consistent creation/removal of `$DEV1` ingress qdisc, and exact `matchCount` results for `get` and `show` output. Strong runtime signals are correct rejection of malformed `u32` forms, stable rendering of `cmp` and `canid` expressions, and correct listing when multiple basic filters exist.
