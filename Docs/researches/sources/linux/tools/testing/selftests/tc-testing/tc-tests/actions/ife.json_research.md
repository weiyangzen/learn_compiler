# Research: sources/linux/tools/testing/selftests/tc-testing/tc-tests/actions/ife.json

## Purpose
`ife.json` is a large tc-testing catalog for the Intermediate Functional Block Encapsulation (`ife`) action. It validates encode/decode modes, metadata handling, control actions, index bounds, listing/flushing, replacement, deletion, cookies, and combinations of metadata fields.

## Important APIs/Data Structures
The file contains 50 JSON test objects with categories `actions` and `ife`. Commands use `tc actions add/replace/delete/list/flush action ife` with `encode` or `decode`, `allow` or `use`, metadata keys such as `mark`, `prio`, and `tcindex`, control actions, indexes, and cookies. Expected exits include `0` and `255`.

## Control Flow
Each test sets up a known ife action state, runs the target operation, verifies via `tc action get/list action ife`, matches output counts, and usually flushes in teardown. The cases progress from simple encode controls through metadata bounds, decode mode, multi-metadata combinations, replacement across modes, and invalid index/control cases.

## Dependencies
The catalog depends on iproute2 `tc`, kernel ife action support, metadata modules for mark/prio/tcindex, and tdc variable substitution. It also relies on tc output formatting for encoded metadata and default actions.

## Integration Points
This is the broadest action catalog in the listed set and provides detailed parser/state coverage for ife through the same tdc JSON schema used by other action families.

## Risks
IFE metadata support can depend on kernel modules and configuration. Several tests omit teardown, so clean setup is important. Regexes for metadata order and numeric bounds are sensitive to tc output changes. Large index and mark boundary tests may be affected by parser-side validation changes.

## Test/Build Signals
Pass indicates ife action creation, mutation, display, and deletion behave as expected across encode/decode and metadata variants. Failures should be triaged for missing modules, parser changes, or stale action state.
