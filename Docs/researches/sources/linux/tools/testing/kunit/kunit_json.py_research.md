# Research: sources/linux/tools/testing/kunit/kunit_json.py

## Purpose
Serializes parsed KUnit results into a KernelCI-style JSON object.

## Important APIs/data structures
Defines `Metadata` for `arch`, `def_config`, and `build_dir`, `JsonObj`, `_status_map`, `_get_group_json()`, and `get_json_result()`. It consumes `kunit_parser.Test` trees and `TestStatus` values.

## Control flow
`get_json_result()` creates common metadata fields and calls `_get_group_json()` recursively. Leaf tests become `test_cases`; nested tests become `sub_groups`; counts are placed under `misc`; the root name is overwritten to `KUnit Test Group`.

## Dependencies
Uses `json`, dataclasses, typing, and `kunit_parser`. It is invoked by `kunit.py parse_tests()` when `--json` is requested.

## Integration points
Connects parser output to CI/reporting consumers. Metadata is populated in `kunit.py` from `LinuxSourceTree.arch()` and build arguments.

## Risks
Only success, skipped, and crashed have explicit mappings; all other statuses serialize as `FAIL`. Common fields like `kernel`, `job`, and `lab_name` are `None`, so downstream consumers may need enrichment.

## Test/build signals
`KUnitJsonTest` in `kunit_tool_test.py` checks failed, crashed, skipped, no-test, and nested JSON shapes.
