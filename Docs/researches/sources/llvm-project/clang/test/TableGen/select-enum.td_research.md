# Research: sources/llvm-project/clang/test/TableGen/select-enum.td

Source group: `group-006096-c10e9f7e65af`
Grouped report: `Docs/researches/groups/group-006096-c10e9f7e65af_research.md`

## `sources/llvm-project/clang/test/TableGen/select-enum.td`
Purpose: positive test for `%enum_select` enum emission. The synthetic `Diag` and `Missing*` cases verify that enum namespaces/items are generated with the right numeric positions and that missing labels are tolerated. Study note: this is the happy-path counterpart to `select-enum-errors.td`.
