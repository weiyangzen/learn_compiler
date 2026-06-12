# Research: sources/linux/tools/testing/selftests/tc-testing/tc-tests/actions/mirred.json

## Purpose

This file defines 34 tc-testing cases for the `mirred` traffic-control action. The cases validate creation, lookup, replacement, deletion, flushing, batching, and runtime behavior for packet mirroring and redirection. Coverage includes ingress and egress directions, `mirror` and `redirect` modes, device targets, block targets, control actions, cookies, 32-bit action indexes, `no_percpu`, and loop/self-redirection failure paths.

## Important APIs/Data Structures

The top-level data structure is a JSON array of test-case objects. Each object uses the tc-testing schema fields visible in this file: `id`, `name`, `category`, `plugins`, `setup`, `cmdUnderTest`, `expExitCode`, `verifyCmd`, `matchPattern`, `matchCount`, `teardown`, and for selected block tests `dependsOn`.

The tested API is the `tc actions` CLI for `action mirred`, especially:

- `add action mirred <ingress|egress> <mirror|redirect> ...`
- `replace action mirred ...`
- `del action mirred index <n>`
- `show`, `list`, `ls`, and `get action mirred`
- target selection by `dev <ifname>` or `blockid <id>`
- control actions such as `pass`, `pipe`, `continue`, `reclassify`, `drop`, and `jump <n>`
- metadata options such as `index`, `cookie`, and `no_percpu`

Several tests use shell-generated batches of 32 actions, so the action parser is also tested for repeated `action mirred ...` clauses in one command.

## Control Flow

Most cases start by flushing existing `mirred` state with `$TC actions flush action mirred`, accepting success, empty-state failure, or unsupported cleanup status. They then run one command under test and verify final state with a listing or get command plus a regex match count.

The positive cases create or replace actions and expect `expExitCode` `0`, with regexes confirming direction, mode, target, index, control action, cookie, or `no_percpu`. Negative parser and validation cases expect exit `255` and a zero match count, for example invalid direction `inbound`, invalid mode `remirror`, invalid device `eltoh`, duplicate index, index overflow, both `dev` and `blockid`, or neither target.

The block-target cases add a `clsact` qdisc with an ingress or egress block before creating the action, and remove the qdisc in teardown. Two runtime cases install filters on a dummy interface and then use `ping` to verify that redirecting back to the same dummy output path fails rather than looping successfully.

## Dependencies

Every case requires `nsPlugin`, so execution is intended inside the tc-testing network namespace environment. The commands depend on `$TC`, `$IP`, `$DEV1`, and `$DUMMY` substitutions supplied by the harness. Device-target tests depend on loopback or test dummy devices. Block-target tests include `dependsOn` checks that require `tc action mirred help` to advertise `blockid`.

The runtime redirect tests require qdisc and filter support for `drr`, `clsact`, `matchall`, and `mirred`, plus an addressable dummy interface.

## Integration Points

The file integrates with the tc-testing runner through `category` values `actions` and `mirred`, the `nsPlugin` requirement, and the standard setup/teardown/verify fields. It exercises both action-only management commands and classifier-attached actions via `$TC filter add ... matchall action mirred ...`.

It also touches block-sharing behavior by creating qdiscs with `ingress_block` or `egress_block` and then binding standalone actions to `blockid 21`. JSON verification is used for several block and runtime cases through `$TC -j actions get/list`, which makes those cases sensitive to machine-readable tc output as well as command success.

## Risks

Regexes are tied to tc's textual formatting, including capitalization such as `Egress Mirror to device lo`, spacing around indexes, and cookie placement. Changes in iproute2 output could break tests without indicating a kernel behavior change.

The loop and self-redirect tests use `ping -c1 -W0.01`, which is intentionally short and may be timing-sensitive on slow environments. They also rely on dummy device setup and qdisc/filter capabilities being available in the namespace.

The block-target tests are feature-gated only by a help-text grep for `blockid`; if help output changes or support is partial, gating may become inaccurate. Batch tests assume the shell, `seq`, and command-line length are sufficient for 32 repeated action clauses.

## Test/Build Signals

The file contains 24 success-path tests and 10 expected-failure tests. A healthy run shows success for add/get/list/replace/delete/flush paths, zero matches after failed creations or deletes, and exact batch counts of 32 or 0 after batch add/delete. Expected exit code `255` is a normal pass signal for validation failures, while exit code `0` is required for supported actions and cleanup behavior.
