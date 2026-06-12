# Research: sources/linux/tools/testing/selftests/tc-testing/tc-tests/filters/cgroup.json

## Purpose

`cgroup.json` defines tc-testing coverage for the `cgroup` filter classifier with ematch expressions. It parallels much of the `basic` classifier coverage while validating cgroup-specific filter syntax and action behavior.

## Important APIs and Data Structures

- Test objects use the common tc-testing fields `id`, `name`, `category`, `plugins`, `setup`, `cmdUnderTest`, `expExitCode`, `verifyCmd`, `matchPattern`, `matchCount`, and `teardown`.
- The shared category is `filter/cgroup`; all cases require `nsPlugin`.
- The main command API is `$TC filter add|replace|delete|get dev $DEV1 parent ffff: ... cgroup ...`.
- Match expressions include `cmp(...)`, `u32(...)`, `canid(...)`, and logical combinations with `not`, `and`, and `or`.
- Actions include `drop`, `pass`, `pipe`, `gact drop`, and multi-action sequences with `skbedit mark 7 pipe action gact drop`.
- Fixtures create and remove an ingress qdisc on `$DEV1`.

## Control Flow

Each case installs ingress on `$DEV1`, executes a cgroup filter command, verifies the filter dump, and tears down ingress. The first group adds cgroup filters using `cmp` ematches at link and network layers with byte, halfword, and word widths, optional `trans`, masks, and comparison operators. Logical cases combine `cmp` expressions and verify that the rendered expression preserves the intended boolean structure.

The `u32` group covers valid byte, halfword, and word matches at zero, positive, negative, and `nexthdr+` offsets. It also tests parser rejection for oversized values or masks, missing syntax pieces, and nonnumeric operands with expected exit code `1`. The `canid` group validates SFF and EFF forms, masks, repeated terms, and mixed SFF/EFF expressions. Final lifecycle cases replace a cgroup filter with a different match and delete a cgroup filter, verifying the changed or absent state through `get`.

## Dependencies

The file depends on `$TC`, `$DEV1`, namespace setup via `nsPlugin`, ingress qdisc support, the `cgroup` classifier, and the ematch parsers for `cmp`, `u32`, and `canid`. It also depends on action support for `pass`, `drop`, `pipe`, `gact`, and `skbedit` where those appear in filter commands.

## Integration Points

`cgroup.json` integrates cgroup classifier setup with the shared ematch grammar and tc action binding. It validates that ematch parsing and dump formatting work in a cgroup filter context, and that replace/delete lifecycle operations interact correctly with handles, priorities, protocols, and ingress parent selection.

## Risks

Regexes are coupled to normalized dump text for ematch expressions and action output. Several negative `u32` cases expect exit code `1`, so parser error code changes can break the test file. One malformed-value case uses `basic` in `cmdUnderTest` even though the case is categorized as cgroup, making the test sensitive to whether the runner or reviewer assumes every command uses the file's classifier. Because every test manipulates the same ingress parent on `$DEV1`, cleanup reliability is important.

## Test and Build Signals

Signals include successful loading of all 56 cases, expected exit codes `0` or `1`, correct ingress setup/teardown, one match for valid adds and replacements, zero matches after rejected commands or deletes, stable rendering of `cmp`, `u32`, and `canid` expressions, and correct handling of multiple explicit actions.
