# Research: sources/linux/tools/unittests/kdoc-test.yaml

## Purpose
`kdoc-test.yaml` is the data corpus for dynamic kernel-doc unit tests. It provides C source snippets and expected parser/output results for reStructuredText and man-page generation.

## Important APIs/Data Structures
The top-level `tests` list contains named scenarios with `fname`, `description`, optional `source`, optional `exports`, and `expected` entries. Expected entries may provide raw `rst`/`man` output, structured `kdoc_item` dictionaries, or both.

## Control Flow
`test_kdoc_parser.py` loads this file, iterates each scenario, and dynamically attaches unittest methods to parser and output test classes. For `kdoc_item` expectations, dictionaries are converted into `KdocItem` objects before output comparison. Source-only output cases parse snippets directly and compare generated text.

## Dependencies
The file depends on the YAML loader, the kernel-doc parser/output classes, and schema expectations in `kdoc-test-schema.yaml`. The snippets assume parser transforms for functions, structs, tables, DOC blocks, exports, and other kernel-doc constructs.

## Integration Points
It is the main extension point for adding parser regression tests. New scenarios automatically become unittest methods when the test module imports the YAML.

## Risks
Large literal expected output makes whitespace and timestamp normalization important. The schema and parser test code are more permissive than each other in places, such as scalar versus list exports. Adding names that collide after `test_` prefixing could overwrite dynamic methods.

## Test/Build Signals
Run via `tools/unittests/run.py` or directly through `test_kdoc_parser.py`. Optional schema validation is handled separately by `test_kdoc_test_schema.py`.
