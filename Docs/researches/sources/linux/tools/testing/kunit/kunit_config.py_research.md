# Research: sources/linux/tools/testing/kunit/kunit_config.py

## Purpose
Parses, represents, compares, merges, and writes Kconfig fragments used by the KUnit tool.

## Important APIs/data structures
Defines regexes for `CONFIG_FOO=value` and `# CONFIG_FOO is not set`, immutable `KconfigEntry`, `KconfigParseError`, and mutable `Kconfig`. Key methods are `add_entry()`, `as_entries()`, `is_subset_of()`, `conflicting_options()`, `merge_in_entries()`, and `write_to_file()`.

## Control flow
`parse_file()` reads a path and calls `parse_from_string()`. Parsing strips blank lines, records config assignments and disabled configs as value `n`, ignores comments, and raises on unrecognized non-comment lines. `write_to_file()` appends entries in Kconfig textual form.

## Dependencies
Uses Python dataclasses, regex, and typing only. It is consumed by `kunit_kernel.py` for `.kunitconfig` and `.config` management.

## Integration points
`LinuxSourceTree` uses `Kconfig` to merge user fragments, architecture fragments, and `--kconfig_add` values, then validates generated `.config` as a superset.

## Risks
`write_to_file()` appends rather than truncates, so callers must remove old files when replacement is intended. Parsing supports simple assignments and quoted strings but not the full Kconfig language. Entry order follows dict insertion order and can affect output diffs.

## Test/build signals
`KconfigTest` in `kunit_tool_test.py` validates subset logic, parsing test data, and write/read round trips.
