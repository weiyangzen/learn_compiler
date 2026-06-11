# Research: sources/llvm-project/clang/test/VFS/Inputs/use-external-names.yaml

Source group: `group-006096-c10e9f7e65af`
Grouped report: `Docs/researches/groups/group-006096-c10e9f7e65af_research.md`

## `sources/llvm-project/clang/test/VFS/Inputs/use-external-names.yaml`
Purpose: parameterized overlay for toggling `use-external-names`. It maps a virtual header path to `external-names.h`, allowing tests to compare virtual versus underlying path reporting in preprocessing, diagnostics, debug info, and dependency files. Study note: the flag is the main variable, not the mapping itself.
