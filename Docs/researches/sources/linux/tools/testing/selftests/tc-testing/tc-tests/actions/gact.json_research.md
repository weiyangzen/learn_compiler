# Research: sources/linux/tools/testing/selftests/tc-testing/tc-tests/actions/gact.json

## Purpose
`gact.json` is a tc-testing catalog for the generic action (`gact`) family and shorthand controls such as `pass`, `pipe`, `reclassify`, `drop`, and `continue`. It verifies valid and invalid controls, index bounds, random behavior, cookies, replacement, deletion, listing, flushing, and reference handling.

## Important APIs/Data Structures
The file contains 27 JSON test objects with categories `actions` and `gact`. Expected exits include `0`, `1`, and `255`, reflecting both tc/kernel failures and special cases. Tests use standard tdc setup, command, verification, regex, count, and teardown fields.

## Control Flow
Cases generally flush gact actions, create or manipulate actions by index, verify with `tc action get/list`, then flush. Some tests attach actions to filters to test behavior when an action is referenced. Negative cases cover invalid action names, duplicate indexes, out-of-range indexes, and invalid deletes.

## Dependencies
The catalog depends on iproute2 `tc`, kernel gact action support, qdisc/filter support for reference tests, and tdc variable substitution for devices and tc binary paths.

## Integration Points
This is a foundational action catalog because many other action families reuse the same control-action vocabulary. It validates generic action behavior used throughout tc.

## Risks
Reference-count tests can be sensitive to cleanup ordering and existing qdisc/filter state. Random action behavior and exact failure exit codes may depend on iproute2 and kernel versions. Two tests omit teardown and rely on surrounding cleanup patterns.

## Test/Build Signals
Pass means gact controls and management operations behave as expected. Failures can indicate parser changes, kernel action support gaps, or leaked tc state between cases.
