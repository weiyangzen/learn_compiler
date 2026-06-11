# Research: sources/llvm-project/clang/test/VFS/Inputs/external-names.h

Source group: `group-006096-c10e9f7e65af`
Grouped report: `Docs/researches/groups/group-006096-c10e9f7e65af_research.md`

## `sources/llvm-project/clang/test/VFS/Inputs/external-names.h`
Purpose: header fixture for `use-external-names` tests. It stores `__FILE__` into `*c` and intentionally creates a `const char **` from `char **` to force a diagnostic. Study note: this lets tests check both textual file names and diagnostic/debug-info path reporting.
