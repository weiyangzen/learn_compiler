# Research: sources/linux/tools/unittests/kdoc-test-schema.yaml

## Purpose
`kdoc-test-schema.yaml` describes the expected shape of the kernel-doc YAML test corpus. It is intended for jsonschema validation of `kdoc-test.yaml`.

## Important APIs/Data Structures
The schema models a top-level `tests` array. Each test object has `name`, optional `description`, optional `source`, required `fname`, optional `exports`, and required `expected`. Expected entries can include `kdoc_item`, `rst`, and `man`. `kdoc_item` defines fields such as `name`, `type`, `declaration_start_line`, section maps, parameter lists/descriptions/types, and `other_stuff`.

## Control Flow
The schema itself has no runtime logic. `test_kdoc_test_schema.py` loads it and constructs a Draft7 validator, then validates `kdoc-test.yaml`.

## Dependencies
It depends on jsonschema Draft 7 semantics and YAML parsing by Python `yaml.safe_load()`.

## Integration Points
Dynamic kernel-doc parser/output tests assume this schema has already constrained the YAML enough for direct key access in `test_kdoc_parser.py`.

## Risks
The file's `anyOf` structure appears written as paired `required` keys rather than the usual list-of-schemas shape, so strict schema behavior should be reviewed. The `exports` schema says array, while at least one YAML test uses a scalar string, and parser code handles both.

## Test/Build Signals
Validation is optional at runtime: if the Python `jsonschema` package is unavailable, schema validation is skipped with a warning while other unit tests still run.
