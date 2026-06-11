# Research: sources/libabigail/tests/test-kmi-whitelist.cc

Source group: `group-004748-cd8f370e961b`
Grouped report: `Docs/researches/groups/group-004748-cd8f370e961b_research.md`

## `sources/libabigail/tests/test-kmi-whitelist.cc`
- Purpose: Catch-based unit tests for converting kernel ABI whitelist files into suppression specs.
- Important symbols/config: file-scope paths point into `tests/data/test-kmi-whitelist/`. `test_suppressions_are_consistent()` asserts that generated suppressions always come as one function suppression plus one variable suppression with matching label/mode and a specific `symbol_name_not_regex_str()`. Test cases cover empty input, duplicates, multiple files, and multi-section whitelist files.
- Dependencies/integration/risks/study notes: depends on `gen_suppr_spec_from_kernel_abi_whitelists` from `abg-tools-utils` and suppression RTTI helpers from `abg-suppression`. The tests are intentionally structural: they verify generated regex composition and consistency, not downstream application of those suppressions.
