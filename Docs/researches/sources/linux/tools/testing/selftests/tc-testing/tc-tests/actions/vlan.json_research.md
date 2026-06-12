# Research: sources/linux/tools/testing/selftests/tc-testing/tc-tests/actions/vlan.json

## Purpose

`vlan.json` defines tc-testing coverage for the `vlan` action. It checks VLAN tag pop, push, and modify modes; action control opcodes; boundary validation for indexes, VLAN IDs, and IEEE 802.1p priorities; replacement and deletion semantics; cookies; batch action operations; and `no_percpu` display.

## Important APIs and Data Structures

- Test objects use `id`, `name`, `category`, `plugins`, `setup`, `cmdUnderTest`, `expExitCode`, `verifyCmd`, `matchPattern`, `matchCount`, and `teardown`.
- The shared category is `actions/vlan`; all cases require `nsPlugin`.
- The primary command API is `$TC actions add|replace|del|flush action vlan ...`.
- VLAN action modes are `pop`, `push`, and `modify`.
- Important parameters include `id`, `protocol`, `priority`, `index`, `cookie`, `no_percpu`, and control outcomes `pipe`, `pass`, `drop`, `reclassify`, `continue`, `jump`, `trap`, and `goto chain`.
- Batch tests build many `action vlan ...` argument fragments in `bash -c` loops and pass them to `$TC actions add` or `$TC actions del`.

## Control Flow

Most cases start by flushing all VLAN actions, run one command under test, verify either `actions list action vlan` or `actions get action vlan index N`, and flush again during teardown. The first group installs `pop` actions with each supported control opcode and one invalid opcode. The push and modify groups check default protocol/priority behavior, explicit `802.1Q` and `802.1AD` protocols, maximum valid VLAN ID and priority values, and invalid oversized values.

Replacement cases seed an indexed action and then replace its VLAN ID, protocol, priority, or cookie. Delete and flush cases seed actions and validate that the listed state disappears. Batch cases create or delete 32 actions using generated command fragments and verify aggregate index lines. The `no_percpu` case validates that the generic action flag is accepted and displayed for a VLAN pop action.

## Dependencies

The file depends on `$TC`, namespace setup via `nsPlugin`, and tc support for the `vlan` action. It also depends on shell availability for the batch tests that invoke `bash -c` and `seq`. The expected output assumes tc normalizes some protocol names in dumps, for example matching lower-case `802.1ad` for one protocol form and defaulting push protocol to `802.1Q` with priority `0`.

## Integration Points

These tests integrate with the tc action subsystem rather than filter or qdisc state. They verify generic action attributes such as index, cookie, control opcode, reference output, and `no_percpu` together with VLAN-specific mode parameters. Batch add/delete cases also exercise tc's ability to parse multiple action specifications in one command invocation.

## Risks

Regexes depend on exact dump formatting for `pop`, `push`, `modify`, protocol spelling, priority display, and reference markers. Boundary tests assume VLAN ID `4094` and priority `7` are accepted while larger examples are rejected with exit `255`. Batch tests rely on shell quoting, loop expansion, and the runner preserving `$TC` inside the nested command. The invalid `goto chain` replacement case verifies that an existing action remains unchanged, so setup correctness is critical for interpreting the result.

## Test and Build Signals

Important signals are valid JSON parsing, all 36 cases loading under category `actions/vlan`, expected exit codes limited to `0` and `255`, and stable setup/teardown flush behavior. Runtime success is shown by correct `matchCount` results for single-action dumps, no residual indexes after delete/flush cases, and exactly the expected aggregate index matches after batch add and delete operations.
