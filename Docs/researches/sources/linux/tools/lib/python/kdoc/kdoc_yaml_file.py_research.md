# Research: sources/linux/tools/lib/python/kdoc/kdoc_yaml_file.py

## Purpose
Serializes kernel-doc parser/output results into YAML test fixtures for unit and regression testing.

## Important APIs/Data Structures
`KDocTestFile` owns `config`, output path, requested YAML content modes, generated `tests`, and a `test_names` de-duplication set. `set_filter()` forwards output filters to formatters. `get_kdoc_item()` converts a `KdocItem`-like object to a dictionary and normalizes line numbers. `output_symbols()` records source, expected `KdocItem`, man output, and rst output per symbol. `write()` emits a YAML document.

## Control Flow
Initialization validates YAML availability and output directory, then creates `ManFormat` and/or `RestFormat` instances based on requested content. `output_symbols()` iterates symbols, builds stable test names, renders expected outputs through selected styles, and appends test records. `write()` registers a multiline string representer and dumps `{"tests": ...}`.

## Dependencies
Uses `os`, optional `yaml`, and `kdoc.kdoc_output.ManFormat`/`RestFormat`.

## Integration Points
Intended for kernel-doc unit tests that compare parser items and formatter output against YAML fixtures.

## Risks
The `ImportError` path calls `sys.exit()` without importing `sys`. `get_kdoc_item()` mutates the dictionary returned by `vars(arg)`, so callers may observe adjusted line numbers. `expected_dict` is reused carefully but should remain per-symbol to avoid leakage.

## Test/Build Signals
Requires PyYAML for write paths. Verify generated YAML for symbols with duplicate names, source retention, line-number normalization, man/rst modes, and absent-symbol cases.
