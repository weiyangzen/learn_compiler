# Research: sources/llvm-project/clang/test/CodeGen/instrument-functions.c

Source group: `group-005768-7765d6e6a3cd`
Grouped report: `Docs/researches/groups/group-005768-7765d6e6a3cd_research.md`

## `sources/llvm-project/clang/test/CodeGen/instrument-functions.c`
Purpose: checks frontend-added function instrumentation attributes for `-finstrument-functions` and `-finstrument-function-entry-bare`. `test1` should carry entry/exit instrumentation attributes; `test2` is excluded by `no_instrument_function`. Dependencies are debug info enabled IR emission and attribute-only checking. Integration role: ensures frontend policy is encoded in function attrs rather than late rewriting. Risk: missing exclusion on annotated functions would be user-visible and recursive.
