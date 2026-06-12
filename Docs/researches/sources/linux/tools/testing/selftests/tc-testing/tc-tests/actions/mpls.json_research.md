# Research: sources/linux/tools/testing/selftests/tc-testing/tc-tests/actions/mpls.json

## Purpose

This file defines 53 tc-testing cases for the `mpls` traffic-control action. The suite validates MPLS action parsing and state reporting for `dec_ttl`, `pop`, `push`, and `mod` operations, including valid controls, cookies, replacement, deletion, flushing, and boundary checks for MPLS label, traffic class, TTL, BOS, protocol, and index-like action state.

## Important APIs/Data Structures

The source is a JSON array of tc-testing case objects with fields such as `id`, `name`, `category`, `plugins`, `setup`, `cmdUnderTest`, `expExitCode`, `verifyCmd`, `matchPattern`, `matchCount`, and `teardown`.

The tested CLI API is `tc actions ... action mpls`, including:

- `mpls dec_ttl <control>`
- `mpls pop protocol <ipv4|mpls_mc>`
- `mpls push [protocol mpls_mc] label <label> [tc <n>] [ttl <n>] [bos <0|1>]`
- `mpls mod label <label>`, `mod tc <n>`, `mod ttl <n>`, and `mod bos <n>`
- action controls `pipe`, `pass`, `drop`, `reclassify`, `continue`, `jump <n>`, and `trap`
- `cookie` metadata and `index` addressing for `get`, `replace`, and `del`

The data structure encoded by the expected output includes normalized protocol names, decimalized labels, key MPLS header fields, control action names, reference counts, and optional cookies.

## Control Flow

Each test isolates state by flushing `action mpls` during setup and teardown. Positive tests add an action, then verify `list` or `get` output with a regex. Negative tests intentionally pass invalid syntax or out-of-range values and require exit code `255` with zero matching actions.

The `dec_ttl` block checks all supported controls plus cookies and rejects data-plane modification fields that are not valid for `dec_ttl`. The `pop` block verifies required protocol handling and rejects unrelated label, tc, ttl, and bos options. The `push` block validates default `mpls_uc`, explicit `mpls_mc`, optional label/tc/ttl/bos fields, max-length cookies, and rejects missing labels, wrong protocol, label overflow, tc overflow, and TTL zero.

The `mod` block validates independent modification of label, tc, ttl, and bos, including lower and upper bounds. It rejects invalid labels, reserved implicit-null label 3, TTL zero, TTL overflow, BOS overflow, and protocol use with `mod`. The final cases replace an existing push action, delete a pop action, and flush all MPLS actions.

## Dependencies

All cases require `nsPlugin`. The runner must provide `$TC` and a kernel/iproute2 combination that supports the MPLS action and its printed output. The tests also depend on the harness accepting flush failure codes in setup for empty or unsupported state.

No file-level device setup is visible in this JSON; these are action-management tests rather than classifier traffic tests.

## Integration Points

The file integrates through categories `actions` and `mpls`. It is consumed by the tc-testing runner as declarative test data: setup commands establish action state, `cmdUnderTest` invokes the action parser, and verification commands compare the resulting `tc actions` output with `matchPattern` and `matchCount`.

The cases map directly onto iproute2's MPLS action grammar and the kernel action object's netlink-visible state. Replacement and delete tests ensure that action indexes connect parser operations to existing kernel action instances.

## Risks

The suite is sensitive to textual output formatting, especially protocol spelling (`ip`, `mpls_uc`, `mpls_mc`), the word `modify` versus `mod`, TTL and label normalization, and cookie placement after `ref`. Any output-only change could produce false failures.

Boundary values are important: label max is `0xfffff`/1048575, label 1048576 must fail, TC must be 0 through 7, TTL must be 1 through 255, and BOS must be 0 or 1. A regression in either parser range checks or expected-output normalization could affect many cases.

Some tests assume that `pop protocol ipv4` prints as `protocol ip`. The suite also assumes that unsupported combinations fail before creating state, so cleanup and zero match counts are part of the correctness signal.

## Test/Build Signals

The file contains 31 success-path tests and 22 expected-failure tests. Passing signals include correct add/list/get behavior for all MPLS verbs, successful replace/delete/flush operations, and no residual state after invalid commands. Expected exit code `255` is used as a pass condition for invalid grammar or range tests.
