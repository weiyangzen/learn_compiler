# Research: sources/linux/tools/testing/selftests/tc-testing/tc-tests/actions/connmark.json

## Purpose
`connmark.json` is a tc-testing catalog for `tc action connmark`. It verifies default creation, action controls, zone arguments, listing, flushing, replacement, deletion, and invalid index handling.

## Important APIs/Data Structures
The file contains 15 JSON test objects with categories `actions` and `connmark`. Standard tdc fields define setup, command, expected exit, verification command, regex match pattern/count, and teardown. Expected exits include `0` for valid operations and `255` for invalid operations such as bad deletes.

## Control Flow
Most tests flush connmark state, run an add/replace/delete/list/flush command, verify with `tc action get` or `tc action list`, and then flush in teardown. Control-action cases cover `pass`, `drop`, `pipe`, `reclassify`, `continue`, and `jump`; zone cases verify that supplied zone values appear in tc output.

## Dependencies
The catalog depends on iproute2 `tc`, kernel `connmark` action support, conntrack-related kernel configuration, and tdc substitutions such as `$TC`.

## Integration Points
These tests are part of the `tc-tests/actions` suite consumed by tdc. They validate one action family through the same setup/execute/verify/teardown pipeline used by the other action JSON files.

## Risks
Connmark depends on kernel networking features that may not be available in all test kernels. Regexes are sensitive to tc output wording and action ordering. Jump control and index behavior can vary if iproute2 validation changes before netlink submission.

## Test/Build Signals
Pass means valid connmark actions are visible through tc and invalid operations fail with expected exit codes. Failures commonly indicate missing action support, tc syntax changes, or output format drift.
