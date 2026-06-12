# Research: sources/linux/tools/testing/selftests/tc-testing/tc-tests/actions/ctinfo.json

## Purpose
`ctinfo.json` is a tc-testing catalog for `tc action ctinfo`. It verifies default creation, DSCP and cpmark options, zones, action controls, replacement, deletion, listing, flushing, cookies, and invalid `goto chain` control.

## Important APIs/Data Structures
The file contains 12 JSON test objects with categories `actions` and `ctinfo`. It uses standard tdc fields and expected exits `0` and `255`. Commands cover `dscp`, `cpmark`, `zone`, `drop`, `pass`, cookies, indexes, and invalid chain control.

## Control Flow
Tests flush ctinfo actions, execute the target add/replace/delete/list/flush command, verify through `tc action get/list action ctinfo`, match expected output counts, and flush in teardown. Negative tests assert invalid deletes or controls fail and do not leave matching state.

## Dependencies
The catalog depends on iproute2 `tc`, kernel ctinfo action support, conntrack metadata support, and stable tc output for ctinfo flags and masks.

## Integration Points
It is discovered under `tc-tests/actions` and exercises ctinfo-specific behavior through the generic tdc runner.

## Risks
ctinfo may be unavailable on kernels lacking the action module. Regexes for DSCP/cpmark masks and zone values can break on output formatting changes. Invalid control behavior may move between iproute2 parser and kernel validation.

## Test/Build Signals
Pass indicates ctinfo actions are accepted, rejected, displayed, and removed according to the catalog expectations.
